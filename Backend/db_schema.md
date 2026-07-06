# Dentistry Database Schema

> **Note:** All date/timestamp fields (e.g. `created_on`, `updated_on`, `scheduled_start`, `otp_time`, `dob`, etc.) store time as **Unix epoch milliseconds** (bigint).

## Master Tables

### appointment_status_master
| Field | Data Type | Constraints |
|-------|-----------|-------------|
| status_id | int | PK, AI |
| name | string | NOT NULL, UNIQUE |
| created_on | bigint | NOT NULL |

---

### relationship_master
| Field | Data Type | Constraints |
|-------|-----------|-------------|
| relationship_id | int | PK, AI |
| name | string | NOT NULL, UNIQUE |
| created_on | bigint | NOT NULL |

---

### role_master
| Field | Data Type | Constraints |
|-------|-----------|-------------|
| role_id | int | PK, AI |
| name | string | NOT NULL, UNIQUE |
| created_on | bigint | NOT NULL |

---

### procedures
| Field | Data Type | Constraints | Remarks |
|-------|-----------|-------------|---------|
| procedure_id | int | PK, AI | |
| name | string | NOT NULL | |
| procedure_time | int | NULL | Duration in minutes — NULL means use clinic default from clinic_settings |
| created_on | bigint | NOT NULL | |
| updated_on | bigint | NOT NULL | |

---

## clinics
| Field | Data Type | Constraints |
|-------|-----------|-------------|
| clinic_id | int | PK, AI |
| name | string | NOT NULL |
| map_url | string | NULL |
| default_appointment_duration | int | NOT NULL, DEFAULT 30 | In minutes — used when procedure_time is NULL |
| created_on | bigint | NOT NULL |
| updated_on | bigint | NOT NULL |

---

## staff
| Field | Data Type | Constraints | Remarks |
|-------|-----------|-------------|---------|
| staff_id | int | PK, AI | |
| role_id | int | FK, NOT NULL | References role_master.role_id |
| first_name | string | NOT NULL | |
| last_name | string | NULL | |
| gender | enum(male, female, prefer_not_to_say) | NULL | |
| phone_number | string | NOT NULL | |
| created_on | bigint | NOT NULL | |
| updated_on | bigint | NOT NULL | |

---

## staff_credentials
| Field | Data Type | Constraints | Remarks |
|-------|-----------|-------------|---------|
| auth_id | int | PK, AI | |
| staff_id | int | FK, NOT NULL | References staff.staff_id |
| firebase_uid | string | UNIQUE, NULL	 | Firebase UID linked after first login. Firebase gives each verified phone a UID.|
| is_verified | boolean | NOT NULL, DEFAULT 0 | For future signup/login feature |
| created_on | bigint | NOT NULL | |
| updated_on | bigint | NOT NULL | |

---

## staff_clinic_map
| Field | Data Type | Constraints | Remarks |
|-------|-----------|-------------|---------|
| id | int | PK, AI | |
| staff_id | int | FK, NOT NULL | References staff.staff_id |
| clinic_id | int | FK, NOT NULL | References clinics.clinic_id |
| assigned_on | bigint | NOT NULL | |
| removed_on | bigint | NULL | NULL means currently active |

---

## patients
| Field | Data Type | Constraints | Remarks |
|-------|-----------|-------------|---------|
| patient_id | int | PK, AI | |
| first_name | string | NOT NULL | |
| last_name | string | NULL | |
| gender | enum(male, female, prefer_not_to_say) | NULL | |
| phone_number | string | NULL | NULL for patients under 18 |
| dob | bigint | NULL | |
| emergency_contact_name | string | NULL | |
| emergency_contact_relation_id | int | FK, NULL | References relationship_master.relationship_id |
| emergency_contact_phone_number | string | NULL | |
| created_on | bigint | NOT NULL | |
| updated_on | bigint | NOT NULL | |
| created_by | int | FK, NOT NULL | References staff.staff_id | 
| updated_by | int|  FK, NOT NULL | References staff.staff_id | 

---

## appointments
| Field | Data Type | Constraints | Remarks |
|-------|-----------|-------------|---------|
| appointment_id | int | PK, AI | |
| doctor_id | int | FK, NOT NULL | References staff.staff_id |
| patient_id | int | FK, NOT NULL | References patients.patient_id |
| procedure_id | int | FK, NOT NULL | References procedures.procedure_id |
| clinic_id | int | FK, NOT NULL | References clinics.clinic_id |
| status_id | int | FK, NOT NULL | References appointment_status_master.status_id |
| scheduled_start | bigint | NOT NULL | |
| scheduled_end | bigint | NOT NULL | |
| notif_24h_sent | boolean | NOT NULL, DEFAULT false | True once the 24-hour WhatsApp reminder has been sent |
| notif_2h_sent | boolean | NOT NULL, DEFAULT false | True once the 2-hour WhatsApp reminder has been sent |
| created_on | bigint | NOT NULL | |
| updated_on | bigint | NOT NULL | |
| created_by | int | FK, NOT NULL | References staff.staff_id | 
| updated_by | int|  FK, NOT NULL | References staff.staff_id | 
---

## appointment_status_log
| Field | Data Type | Constraints | Remarks |
|-------|-----------|-------------|---------|
| log_id | int | PK, AI | |
| appointment_id | int | FK, NOT NULL | References appointments.appointment_id |
| status_id | int | FK, NOT NULL | References appointment_status_master.status_id |
| updated_by | int | FK, NOT NULL | References staff.staff_id |
| updated_on | bigint | NOT NULL | |


## staff_notes
| Field | Data Type | Constraints | Remarks |
|-------|-----------|-------------|---------|
| note_id | int | PK, AI | |
| patient_id | int | FK, NULL | References patients.patient_id — NULL if note is about staff themselves |
| source | enum(staff, system) | NOT NULL | staff = manually written, system = auto-generated |
| note_type | enum(text, image, voice) | NOT NULL | Type of note |
| description | text | NULL | Populated when note_type = text |
| image_url | string | NULL | Populated when note_type = image |
| voice_note_url | string | NULL | Populated when note_type = voice |
|is_deleted | bool | Boolean NOT NULL | True if deleted by staff|
| created_by | int | FK, NULL | References staff.staff_id — NULL if source = system |
| created_on | bigint | NOT NULL | |
| updated_by | int | FK, NULL | References staff.staff_id — NULL if source = system |
| updated_on | bigint | NOT NULL | |

## notification_logs
| Field | Data Type | Constraints | Remarks |
|-------|-----------|-------------|---------|
| log_id | int | PK, AI | |
| patient_id | int | FK, NOT NULL | References patients.patient_id |
| appointment_id | int | FK, NULL | References appointments.appointment_id — NULL for non-appointment notifications |
| channel | enum(whatsapp, sms, email) | NOT NULL | Delivery channel used |
| recipient | string | NOT NULL | Phone number or email the notification was sent to |
| message | text | NOT NULL | Notification message content |
| status | enum(pending, sent, delivered, failed) | NOT NULL, DEFAULT 'pending' | Delivery status |
| created_on | bigint | NOT NULL | |