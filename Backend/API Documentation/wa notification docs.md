# WhatsApp Appointment Notification — Backend Approach

## Overview

When an appointment is booked, the system sends two WhatsApp reminders to the patient via the Twilio WhatsApp API:

- **24 hours before** the appointment
- **2 hours before** the appointment

For patients under 18 (no `phone_number`), the notification is sent to their **emergency contact's phone number** instead.

---

## How It Works

### Required Schema Change (appointments table)

Add two boolean columns to the `appointments` table to track whether each reminder has been sent:

| Column | Type | Default | Purpose |
|--------|------|---------|---------|
| `notif_24h_sent` | `boolean` | `false` | Marks when the 24-hour reminder has been sent |
| `notif_2h_sent` | `boolean` | `false` | Marks when the 2-hour reminder has been sent |

---

### Cron Job (runs every 5 minutes)

On each tick, the cron runs two queries against the `appointments` table:

**24-hour reminder — pick up appointments where:**
- `notif_24h_sent = false`
- `scheduled_start - now <= 24 hours`
- `scheduled_start > now` (appointment hasn't passed yet)
- status is NOT cancelled / completed

**2-hour reminder — pick up appointments where:**
- `notif_2h_sent = false`
- `scheduled_start - now <= 2 hours`
- `scheduled_start > now`
- status is NOT cancelled / completed


---

### Determining the Recipient

For each appointment, the recipient phone number is resolved as follows:

1. If patient has a `phone_number` → send to patient
2. Else if patient has an `emergency_contact_phone_number` → send to emergency contact
3. Else → skip (no number available)

---

### Sending the Notification

For each appointment returned by either query:

1. Resolve the recipient phone number (see above).
2. Build the WhatsApp message using patient, doctor, and clinic details.
3. Call the **Twilio WhatsApp API**.
4. On success: set `notif_24h_sent = true` or `notif_2h_sent = true` on the appointment.
5. Write a record to `notification_logs` (for audit trail).


---

## Edge Cases

| Scenario | Handling |
|----------|----------|
| Patient is under 18 (no `phone_number`) | Send to `emergency_contact_phone_number` instead |
| Patient has no phone number AND no emergency contact | Skip; no notification sent, no log entry created |
| Appointment is cancelled before reminder fires | Cron query filters out cancelled/completed statuses |
| Appointment is rescheduled after a reminder was sent | Reset `notif_24h_sent` and/or `notif_2h_sent` to `false` when `scheduled_start` changes, so reminders fire again at the new time |
| Twilio API returns an error | Flag is NOT set to `true`; appointment stays in the pool and is retried on the next cron tick |
| Cron misses a tick (server restart) | No data is lost — flags remain `false` and the cron picks them up on the next run |

---

## Component Summary

```
Cron Job (runs every 5 minutes):
  ├── Query: appointments where notif_24h_sent = false AND scheduled_start - now <= 24h
  │     └── For each:
  │           ├── Resolve recipient (patient phone → emergency contact phone → skip)
  │           ├── Send WA via Twilio
  │           ├── Set notif_24h_sent = true
  │           └── Write to notification_logs
  └── Query: appointments where notif_2h_sent = false AND scheduled_start - now <= 2h
        └── For each:
              ├── Resolve recipient (patient phone → emergency contact phone → skip)
              ├── Send WA via Twilio
              ├── Set notif_2h_sent = true
              └── Write to notification_logs

On appointment RESCHEDULE:
  └── Reset notif_24h_sent and notif_2h_sent to false
```

---

## Dependencies

- **Twilio SDK** — for sending WhatsApp messages via the Twilio WhatsApp Business API
- **node-cron** (or equivalent) — for scheduling the recurring job
- **notification_logs table** — already in schema; used for audit trail of sent messages
