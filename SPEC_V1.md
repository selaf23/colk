# Colk - Dental Clinic Appointment Manager
## Detailed Technical Specification v1 (Production-Ready MVP)

---

## 1. Overview

Colk is a revenue-optimized dental clinic appointment management system built with Go (backend) and React (frontend), enhanced with AI features. Designed around Unix philosophy: small, focused modules that compose into a powerful system. Production-ready from day one with full clinical records, odontogram, treatment plans, budgets, and insurance billing.

**Tech Stack:**
- **Backend:** Go 1.26.2 + SQLite
- **Frontend:** React 19 + TypeScript + Vite
- **AI:** Hybrid (OpenAI API + Ollama local)
- **Auth:** JWT with role-based access control

---

## 2. Architecture

### 2.1 Directory Structure

```
colk/
├── server/                          # Go Backend
│   ├── cmd/
│   │   ├── api/                     # HTTP API server
│   │   │   └── main.go
│   │   └── worker/                  # Background job runner
│   │       └── main.go
│   │
│   ├── pkg/                         # Public domain packages
│   │   ├── appointment/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── patient/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── clinical/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── odontogram/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── treatment/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── billing/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── insurance/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── budget/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── notification/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── staff/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── attachment/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── auth/
│   │   │   ├── jwt.go
│   │   │   ├── middleware.go
│   │   │   └── password.go
│   │   └── db/
│   │       ├── db.go
│   │       └── migrate.go
│   │
│   ├── internal/
│   │   ├── ai/
│   │   │   ├── provider/
│   │   │   │   ├── provider.go
│   │   │   │   ├── openai.go
│   │   │   │   └── ollama.go
│   │   │   └── features/
│   │   │       ├── search.go
│   │   │       ├── noshow.go
│   │   │       ├── codes.go
│   │   │       ├── scheduler.go
│   │   │       └── analytics.go
│   │   ├── config/
│   │   │   └── config.go
│   │   ├── http/
│   │   │   ├── router.go
│   │   │   ├── handlers/
│   │   │   │   ├── appointment.go
│   │   │   │   ├── patient.go
│   │   │   │   ├── clinical.go
│   │   │   │   ├── odontogram.go
│   │   │   │   ├── treatment.go
│   │   │   │   ├── billing.go
│   │   │   │   ├── insurance.go
│   │   │   │   ├── budget.go
│   │   │   │   ├── staff.go
│   │   │   │   ├── attachment.go
│   │   │   │   ├── auth.go
│   │   │   │   ├── ai.go
│   │   │   │   └── search.go
│   │   │   └── middleware/
│   │   │       ├── auth.go
│   │   │       ├── logging.go
│   │   │       ├── cors.go
│   │   │       └── recovery.go
│   │   └── worker/
│   │       ├── worker.go
│   │       ├── notifications.go
│   │       ├── noshow.go
│   │       └── recall.go
│   │
│   ├── migrations/
│   │   └── 001_init.sql
│   ├── go.mod
│   └── go.sum
│
├── client/                          # React Frontend
│   ├── src/
│   │   ├── api/
│   │   │   ├── client.ts
│   │   │   ├── appointments.ts
│   │   │   ├── patients.ts
│   │   │   ├── clinical.ts
│   │   │   ├── odontogram.ts
│   │   │   ├── treatments.ts
│   │   │   ├── billing.ts
│   │   │   ├── insurance.ts
│   │   │   ├── budgets.ts
│   │   │   ├── staff.ts
│   │   │   ├── attachments.ts
│   │   │   ├── auth.ts
│   │   │   └── ai.ts
│   │   ├── components/
│   │   │   ├── Calendar.tsx
│   │   │   ├── AppointmentForm.tsx
│   │   │   ├── OdontogramChart.tsx
│   │   │   ├── OdontogramTooth.tsx
│   │   │   ├── ClinicalTimeline.tsx
│   │   │   ├── ClinicalRecordForm.tsx
│   │   │   ├── TreatmentPlan.tsx
│   │   │   ├── TreatmentPhaseList.tsx
│   │   │   ├── BudgetEstimator.tsx
│   │   │   ├── BudgetPreview.tsx
│   │   │   ├── InsuranceCard.tsx
│   │   │   ├── ClaimsTracker.tsx
│   │   │   ├── PaymentPlanForm.tsx
│   │   │   ├── AttachmentGallery.tsx
│   │   │   ├── PatientList.tsx
│   │   │   ├── PatientRecord.tsx
│   │   │   ├── StaffSchedule.tsx
│   │   │   ├── InvoicePanel.tsx
│   │   │   ├── NotificationBell.tsx
│   │   │   ├── AISearchBar.tsx
│   │   │   ├── NoshowBadge.tsx
│   │   │   ├── BillingCodePicker.tsx
│   │   │   ├── RevenueDashboard.tsx
│   │   │   └── Layout.tsx
│   │   ├── pages/
│   │   │   ├── Login.tsx
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Appointments.tsx
│   │   │   ├── PatientDetail.tsx
│   │   │   ├── Patients.tsx
│   │   │   ├── ClinicalRecord.tsx
│   │   │   ├── Staff.tsx
│   │   │   └── Billing.tsx
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── useAppointments.ts
│   │   │   └── useNotifications.ts
│   │   ├── context/
│   │   │   └── AuthContext.tsx
│   │   ├── types/
│   │   │   ├── appointment.ts
│   │   │   ├── patient.ts
│   │   │   ├── clinical.ts
│   │   │   ├── odontogram.ts
│   │   │   ├── treatment.ts
│   │   │   ├── billing.ts
│   │   │   ├── insurance.ts
│   │   │   ├── budget.ts
│   │   │   ├── staff.ts
│   │   │   └── user.ts
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── package.json
│   └── vite.config.ts
│
└── .env.example
```

---

## 3. Database Schema

### 3.1 Core Tables

```sql
-- Users (all staff with role-based access)
CREATE TABLE users (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    username      TEXT    NOT NULL UNIQUE,
    password_hash TEXT    NOT NULL,
    role          TEXT    NOT NULL CHECK(role IN ('admin', 'dentist', 'receptionist', 'hygienist')),
    email         TEXT    NOT NULL,
    first_name    TEXT    NOT NULL,
    last_name     TEXT    NOT NULL,
    is_active     INTEGER NOT NULL DEFAULT 1,
    created_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Patients
CREATE TABLE patients (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    first_name  TEXT    NOT NULL,
    last_name   TEXT    NOT NULL,
    phone       TEXT    NOT NULL,
    email       TEXT,
    dob         DATE,
    address     TEXT,
    notes       TEXT,
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Staff availability schedules
CREATE TABLE staff_schedules (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id     INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    day_of_week INTEGER NOT NULL CHECK(day_of_week BETWEEN 0 AND 6),
    start_time  TEXT    NOT NULL,
    end_time    TEXT    NOT NULL,
    is_available INTEGER NOT NULL DEFAULT 1,
    UNIQUE(user_id, day_of_week)
);

-- Appointments
CREATE TABLE appointments (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id  INTEGER NOT NULL REFERENCES patients(id) ON DELETE RESTRICT,
    dentist_id  INTEGER NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    start_time  DATETIME NOT NULL,
    end_time    DATETIME NOT NULL,
    status      TEXT    NOT NULL DEFAULT 'scheduled'
                    CHECK(status IN ('scheduled', 'confirmed', 'in_progress', 'completed', 'cancelled', 'no_show')),
    procedure   TEXT,
    notes       TEXT,
    noshow_risk INTEGER CHECK(noshow_risk BETWEEN 0 AND 100),
    created_by  INTEGER NOT NULL REFERENCES users(id),
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 3.2 Clinical Records

```sql
-- Allergies
CREATE TABLE allergies (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id  INTEGER NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    allergen    TEXT    NOT NULL,
    severity    TEXT    NOT NULL DEFAULT 'mild' CHECK(severity IN ('mild', 'moderate', 'severe')),
    notes       TEXT,
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Medical conditions
CREATE TABLE medical_conditions (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id  INTEGER NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    condition   TEXT    NOT NULL,
    diagnosed_date DATE,
    notes       TEXT,
    active      INTEGER NOT NULL DEFAULT 1,
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Current medications
CREATE TABLE medications (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id  INTEGER NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    name        TEXT    NOT NULL,
    dosage      TEXT,
    frequency   TEXT,
    prescribed_by TEXT,
    start_date  DATE,
    end_date    DATE,
    active      INTEGER NOT NULL DEFAULT 1,
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Clinical records (visit notes, diagnoses)
CREATE TABLE clinical_records (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id     INTEGER NOT NULL REFERENCES patients(id) ON DELETE RESTRICT,
    appointment_id INTEGER REFERENCES appointments(id) ON DELETE SET NULL,
    dentist_id     INTEGER NOT NULL REFERENCES users(id),
    visit_date     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    chief_complaint TEXT,
    findings       TEXT,
    diagnosis      TEXT,
    treatment_done TEXT,
    follow_up      TEXT,
    notes          TEXT,
    created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Attachments (X-rays, photos, documents)
CREATE TABLE attachments (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id  INTEGER NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    appointment_id INTEGER REFERENCES appointments(id) ON DELETE SET NULL,
    file_path   TEXT    NOT NULL,
    file_type   TEXT    NOT NULL CHECK(file_type IN ('xray', 'photo', 'document', 'scan')),
    description TEXT,
    tooth_number INTEGER CHECK(tooth_number BETWEEN 11 AND 48),
    created_by  INTEGER NOT NULL REFERENCES users(id),
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 3.3 Odontogram (Dental Chart)

```sql
-- FDI notation: teeth 11-18, 21-28, 31-38, 41-48
-- Surfaces: M (Mesial), D (Distal), O (Occlusal), B (Buccal), L (Lingual)
-- Statuses: healthy, caries, filling, crown, root_canal, missing, extraction_planned, implant, bridge
CREATE TABLE odontogram (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id  INTEGER NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    tooth_number INTEGER NOT NULL CHECK(tooth_number BETWEEN 11 AND 48),
    surface     TEXT CHECK(surface IN ('M', 'D', 'O', 'B', 'L') OR surface IS NULL),
    status      TEXT    NOT NULL DEFAULT 'healthy'
                    CHECK(status IN ('healthy', 'caries', 'filling', 'crown', 'root_canal', 'missing', 'extraction_planned', 'implant', 'bridge')),
    notes       TEXT,
    created_by  INTEGER NOT NULL REFERENCES users(id),
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(patient_id, tooth_number, COALESCE(surface, ''))
);

-- Odontogram history (tracks changes over time)
CREATE TABLE odontogram_history (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    odontogram_id INTEGER NOT NULL REFERENCES odontogram(id) ON DELETE CASCADE,
    patient_id  INTEGER NOT NULL REFERENCES patients(id),
    tooth_number INTEGER NOT NULL,
    surface     TEXT,
    old_status  TEXT,
    new_status  TEXT,
    changed_by  INTEGER NOT NULL REFERENCES users(id),
    changed_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 3.4 Treatments & Phases

```sql
-- Treatment plans (multi-visit treatments)
CREATE TABLE treatments (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id     INTEGER NOT NULL REFERENCES patients(id) ON DELETE RESTRICT,
    dentist_id     INTEGER NOT NULL REFERENCES users(id),
    title          TEXT    NOT NULL,
    description    TEXT,
    status         TEXT    NOT NULL DEFAULT 'proposed'
                       CHECK(status IN ('proposed', 'approved', 'in_progress', 'completed', 'cancelled', 'declined')),
    priority       TEXT    NOT NULL DEFAULT 'normal' CHECK(priority IN ('urgent', 'normal', 'elective')),
    tooth_numbers  TEXT,
    estimated_cost REAL    NOT NULL,
    insurance_covered REAL DEFAULT 0,
    patient_portion REAL,
    proposed_date  DATE    NOT NULL,
    approved_date  DATE,
    completed_date DATE,
    notes          TEXT,
    created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Treatment phases (individual visits within a treatment)
CREATE TABLE treatment_phases (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    treatment_id INTEGER NOT NULL REFERENCES treatments(id) ON DELETE CASCADE,
    phase_number INTEGER NOT NULL,
    title        TEXT    NOT NULL,
    description  TEXT,
    status       TEXT    NOT NULL DEFAULT 'pending'
                     CHECK(status IN ('pending', 'scheduled', 'completed', 'skipped')),
    appointment_id INTEGER REFERENCES appointments(id) ON DELETE SET NULL,
    estimated_cost REAL NOT NULL,
    completed_at DATETIME,
    notes        TEXT,
    created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 3.5 Budgets & Estimates

```sql
-- Budgets (cost estimates for patient approval)
CREATE TABLE budgets (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id     INTEGER NOT NULL REFERENCES patients(id) ON DELETE RESTRICT,
    treatment_id   INTEGER REFERENCES treatments(id) ON DELETE SET NULL,
    title          TEXT    NOT NULL,
    status         TEXT    NOT NULL DEFAULT 'draft'
                       CHECK(status IN ('draft', 'sent', 'accepted', 'declined', 'expired')),
    subtotal       REAL    NOT NULL,
    insurance_amount REAL  DEFAULT 0,
    discount       REAL    DEFAULT 0,
    total          REAL    NOT NULL,
    valid_until    DATE,
    notes          TEXT,
    created_by     INTEGER NOT NULL REFERENCES users(id),
    created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Budget line items
CREATE TABLE budget_items (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    budget_id   INTEGER NOT NULL REFERENCES budgets(id) ON DELETE CASCADE,
    description TEXT    NOT NULL,
    ada_code    TEXT,
    tooth_number INTEGER CHECK(tooth_number BETWEEN 11 AND 48),
    quantity    INTEGER NOT NULL DEFAULT 1,
    unit_price  REAL    NOT NULL,
    total       REAL    NOT NULL,
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 3.6 Billing & Insurance

```sql
-- Insurance information per patient
CREATE TABLE patient_insurance (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id      INTEGER NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    provider_name   TEXT    NOT NULL,
    policy_number   TEXT    NOT NULL,
    group_number    TEXT,
    subscriber_name TEXT,
    subscriber_dob  DATE,
    relationship    TEXT    DEFAULT 'self',
    coverage_start  DATE,
    coverage_end    DATE,
    annual_max      REAL,
    annual_used     REAL    DEFAULT 0,
    is_primary      INTEGER NOT NULL DEFAULT 1,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Invoices
CREATE TABLE invoices (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    appointment_id INTEGER REFERENCES appointments(id) ON DELETE SET NULL,
    treatment_id   INTEGER REFERENCES treatments(id) ON DELETE SET NULL,
    patient_id     INTEGER NOT NULL REFERENCES patients(id) ON DELETE RESTRICT,
    amount         REAL    NOT NULL,
    ada_code       TEXT,
    description    TEXT,
    status         TEXT    NOT NULL DEFAULT 'pending'
                       CHECK(status IN ('pending', 'paid', 'overdue', 'cancelled')),
    due_date       DATE,
    paid_at        DATETIME,
    created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Insurance claims
CREATE TABLE insurance_claims (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    invoice_id     INTEGER NOT NULL REFERENCES invoices(id) ON DELETE RESTRICT,
    patient_insurance_id INTEGER REFERENCES patient_insurance(id),
    ada_code       TEXT    NOT NULL,
    tooth_number   INTEGER CHECK(tooth_number BETWEEN 11 AND 48),
    diagnosis_code TEXT,
    amount_billed  REAL    NOT NULL,
    amount_approved REAL,
    amount_paid    REAL,
    status         TEXT    NOT NULL DEFAULT 'submitted'
                       CHECK(status IN ('draft', 'submitted', 'processing', 'approved', 'denied', 'paid')),
    denial_reason  TEXT,
    submitted_at   DATETIME,
    processed_at   DATETIME,
    created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Payment plans
CREATE TABLE payment_plans (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id     INTEGER NOT NULL REFERENCES patients(id) ON DELETE RESTRICT,
    total_amount   REAL    NOT NULL,
    remaining      REAL    NOT NULL,
    monthly_amount REAL    NOT NULL,
    start_date     DATE    NOT NULL,
    end_date       DATE,
    status         TEXT    NOT NULL DEFAULT 'active'
                       CHECK(status IN ('active', 'completed', 'defaulted', 'cancelled')),
    created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Payments
CREATE TABLE payments (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    invoice_id      INTEGER REFERENCES invoices(id) ON DELETE SET NULL,
    payment_plan_id INTEGER REFERENCES payment_plans(id) ON DELETE SET NULL,
    patient_id      INTEGER NOT NULL REFERENCES patients(id),
    amount          REAL    NOT NULL,
    method          TEXT    NOT NULL CHECK(method IN ('cash', 'card', 'check', 'insurance', 'transfer')),
    reference       TEXT,
    notes           TEXT,
    created_by      INTEGER NOT NULL REFERENCES users(id),
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 3.7 Notifications, Waitlist, Audit

```sql
-- In-app notifications
CREATE TABLE notifications (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id        INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    appointment_id INTEGER REFERENCES appointments(id) ON DELETE SET NULL,
    message        TEXT    NOT NULL,
    type           TEXT    NOT NULL CHECK(type IN ('reminder', 'cancellation', 'payment_due', 'noshow_alert', 'recall', 'claim_update')),
    is_read        INTEGER NOT NULL DEFAULT 0,
    scheduled_at   DATETIME NOT NULL,
    sent_at        DATETIME,
    created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Waitlist
CREATE TABLE waitlist (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id  INTEGER NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    preferred_start DATETIME,
    preferred_end   DATETIME,
    procedure   TEXT,
    priority    INTEGER NOT NULL DEFAULT 0,
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Audit log
CREATE TABLE audit_log (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id    INTEGER NOT NULL REFERENCES users(id),
    action     TEXT    NOT NULL,
    entity     TEXT    NOT NULL,
    entity_id  INTEGER NOT NULL,
    details    TEXT,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 3.8 Indexes

```sql
CREATE INDEX idx_appointments_start ON appointments(start_time);
CREATE INDEX idx_appointments_status ON appointments(status);
CREATE INDEX idx_appointments_patient ON appointments(patient_id);
CREATE INDEX idx_appointments_dentist ON appointments(dentist_id);
CREATE INDEX idx_odontogram_patient ON odontogram(patient_id);
CREATE INDEX idx_odontogram_tooth ON odontogram(patient_id, tooth_number);
CREATE INDEX idx_clinical_records_patient ON clinical_records(patient_id);
CREATE INDEX idx_clinical_records_date ON clinical_records(visit_date);
CREATE INDEX idx_treatments_patient ON treatments(patient_id);
CREATE INDEX idx_treatments_status ON treatments(status);
CREATE INDEX idx_budgets_patient ON budgets(patient_id);
CREATE INDEX idx_budgets_status ON budgets(status);
CREATE INDEX idx_attachments_patient ON attachments(patient_id);
CREATE INDEX idx_invoices_status ON invoices(status);
CREATE INDEX idx_invoices_patient ON invoices(patient_id);
CREATE INDEX idx_claims_status ON insurance_claims(status);
CREATE INDEX idx_payments_patient ON payments(patient_id);
CREATE INDEX idx_notifications_user ON notifications(user_id, is_read);
CREATE INDEX idx_notifications_scheduled ON notifications(scheduled_at, sent_at);
CREATE INDEX idx_waitlist_patient ON waitlist(patient_id);
CREATE INDEX idx_odontogram_history_patient ON odontogram_history(patient_id);
```

---

## 4. API Specification

### 4.1 Authentication

```
POST /api/auth/login
  Body: { "username": "...", "password": "..." }
  Response: { "token": "...", "refresh_token": "...", "user": {...} }

POST /api/auth/refresh
  Body: { "refresh_token": "..." }
  Response: { "token": "..." }

GET /api/auth/me
  Response: { "id": 1, "username": "...", "role": "admin", "first_name": "...", "last_name": "..." }
```

### 4.2 Appointments

```
GET    /api/appointments?start=&end=&dentist_id=&status=
POST   /api/appointments
GET    /api/appointments/:id
PUT    /api/appointments/:id
DELETE /api/appointments/:id
GET    /api/appointments/conflicts?dentist_id=&start=&end=
```

### 4.3 Patients

```
GET    /api/patients?q=&page=&limit=
POST   /api/patients
GET    /api/patients/:id
PUT    /api/patients/:id
DELETE /api/patients/:id
```

### 4.4 Clinical Records

```
POST   /api/clinical-records
GET    /api/clinical-records?patient_id=&page=
GET    /api/clinical-records/:id
PUT    /api/clinical-records/:id
GET    /api/clinical-records/:id/timeline
```

### 4.5 Allergies / Medical / Medications

```
GET    /api/patients/:id/allergies
POST   /api/patients/:id/allergies
PUT    /api/patients/:id/allergies/:aid
DELETE /api/patients/:id/allergies/:aid

GET    /api/patients/:id/medical-conditions
POST   /api/patients/:id/medical-conditions
PUT    /api/patients/:id/medical-conditions/:mid
DELETE /api/patients/:id/medical-conditions/:mid

GET    /api/patients/:id/medications
POST   /api/patients/:id/medications
PUT    /api/patients/:id/medications/:meid
DELETE /api/patients/:id/medications/:meid
```

### 4.6 Odontogram

```
GET    /api/odontogram?patient_id=
PUT    /api/odontogram/tooth
DELETE /api/odontogram/tooth
GET    /api/odontogram/history?patient_id=
```

`PUT /api/odontogram/tooth` Body:
```json
{
  "patient_id": 1,
  "tooth_number": 14,
  "surface": "O",
  "status": "caries",
  "notes": "Visible decay on occlusal surface"
}
```

### 4.7 Treatments

```
POST   /api/treatments
GET    /api/treatments?patient_id=&status=
GET    /api/treatments/:id
PUT    /api/treatments/:id
GET    /api/treatments/:id/phases
POST   /api/treatments/:id/phases
PUT    /api/treatments/:id/phases/:pid
DELETE /api/treatments/:id/phases/:pid
GET    /api/treatments/:id/budget
```

### 4.8 Budgets

```
POST   /api/budgets
GET    /api/budgets?patient_id=&status=
GET    /api/budgets/:id
PUT    /api/budgets/:id
PUT    /api/budgets/:id/status
POST   /api/budgets/:id/send
POST   /api/budgets/from-treatment/:treatment_id
```

### 4.9 Billing

```
POST   /api/invoices
GET    /api/invoices?patient_id=&status=
GET    /api/invoices/:id
PUT    /api/invoices/:id
PUT    /api/invoices/:id/status
```

### 4.10 Insurance

```
GET    /api/patients/:id/insurance
POST   /api/patients/:id/insurance
PUT    /api/patients/:id/insurance/:iid
DELETE /api/patients/:id/insurance/:iid

POST   /api/insurance/claims
GET    /api/insurance/claims?status=
PUT    /api/insurance/claims/:cid
```

### 4.11 Payments & Payment Plans

```
POST   /api/payments
GET    /api/payments?patient_id=

POST   /api/payment-plans
GET    /api/payment-plans?patient_id=&status=
PUT    /api/payment-plans/:id
PUT    /api/payment-plans/:id/status
```

### 4.12 Attachments

```
POST   /api/attachments                # multipart/form-data
GET    /api/attachments?patient_id=&type=
GET    /api/attachments/:id
DELETE /api/attachments/:id
```

### 4.13 Staff

```
GET    /api/staff
GET    /api/staff/:id/schedule?week_start=
PUT    /api/staff/:id/schedule
```

### 4.14 AI Features

```
POST   /api/ai/schedule/suggest
GET    /api/search?q=
GET    /api/ai/noshow/predict?appointment_id=
POST   /api/ai/billing/suggest-codes
GET    /api/ai/analytics/forecast?period=
GET    /api/ai/analytics/insights
```

### 4.15 Notifications

```
GET    /api/notifications
PUT    /api/notifications/:id/read
PUT    /api/notifications/read-all
```

### 4.16 Waitlist

```
POST   /api/waitlist
GET    /api/waitlist
DELETE /api/waitlist/:id
```

---

## 5. Business Processes (Revenue-Optimized)

### 5.1 Appointment Booking — ≤ 2 clicks

**Flow:**
1. Type patient name (autocomplete) → pick slot (AI suggests optimal) → done
2. AI auto-suggests dentist based on availability + patient history
3. AI predicts duration + no-show risk
4. If risk > 70%: extra reminder scheduled + waitlist backup

**Revenue impact:** +15-25% chair utilization

### 5.2 Clinical Visit — Maximize revenue/visit

**Pre-visit:**
- AI shows dentist: odontogram overview, overdue treatments, allergies (⚠️ alert), patient history

**During visit:**
- Dentist clicks tooth on odontogram → sets status → auto-generates clinical record
- AI flags: "X-ray overdue (14mo)", "3 untreated caries on #14, #36, #47"
- AI suggests treatment: "Based on caries on #14, recommend root canal + crown"

**Checkout:**
- Auto-invoice generated from odontogram changes + clinical record
- AI suggests ADA codes with confidence
- Auto-schedule next visit (6mo cleaning or treatment follow-up)

**Revenue impact:** +20-30% revenue/visit

### 5.3 Treatment Planning & Budgeting

**Flow:**
```
Odontogram shows issue → Create treatment plan → AI generates budget
    ↓
Show patient: Total cost, insurance coverage, out-of-pocket, payment options
    ↓
Patient accepts → Schedule phases → Track progress → Complete → Invoice
Patient declines → AI suggests phased approach (pay over time)
```

**Revenue impact:** +25% case acceptance with transparent budgets

### 5.4 No-Show Prevention

**Creation:** Risk score calculated, high-risk gets 48hr + 24hr reminders
**Cancellation:** Auto-contact waitlist patients, AI suggests best fill
**Result:** -$50K+/year saved from recovered slots

### 5.5 Billing & Collections

**Completion:** Invoice auto-generated from treatment phase completion
**Insurance:** Claims submitted with AI-suggested codes + tooth numbers
**Payment plans:** Large bills split into monthly installments
**Daily scan:** Overdue invoices + denied claims flagged
**Result:** -40% unpaid invoices, -30 days to payment

### 5.6 Patient Retention

**Weekly scan:** 6mo cleaning reminders, win-back for inactive >6mo
**Odontogram-based:** "Patient #42 has 3 untreated caries since last visit"
**Result:** +$2K/patient/year retained

---

## 6. AI Implementation

### 6.1 Provider Interface

```go
type Provider interface {
    Chat(ctx context.Context, messages []Message) (string, error)
}

type HybridProvider struct {
    primary  Provider  // OpenAI GPT-4o-mini
    fallback Provider  // Ollama llama3.2
}
// Graceful fallback: if cloud fails → local
```

### 6.2 NLP Search

Input: `"show john smith caries on molars"` → AI extracts entity + odontogram filter → SQL → results

### 6.3 No-show Prediction

Logistic regression using: past no-show rate, day of week, time, days until, patient tenure, treatment urgency → score 0-100

### 6.4 Billing Code Assistant

AI parses clinical record notes + odontogram status → returns ADA codes with tooth numbers and confidence scores

### 6.5 Smart Scheduling

AI analyzes dentist schedules, existing appointments, patient preferences, treatment urgency → returns top 3 slots with reasoning

### 6.6 Analytics

Time-series forecast + AI-generated insights: "15 patients have untreated caries → estimated $18K revenue if treated within 30 days"

---

## 7. Frontend

### 7.1 Layout

```
┌─────────────────────────────────────────────────────────────────┐
│ Colk  │ 🔍 Cmd+K Search...              │ 🔔 3 │ 👤 Dr. Lee ▼ │
├───────┼─────────────────────────────────────────────────────────┤
│ Today │  MAIN CONTENT AREA                                      │
│ Week  │  (Dashboard, Calendar, Patients, Treatments, Billing)   │
│ Month │                                                         │
│Patients│  [ Floating "New +" button ]                          │
│ Staff │                                                         │
│Billing│                                                         │
└───────┴─────────────────────────────────────────────────────────┘
```

### 7.2 Keyboard Shortcuts

| Key | Action |
|---|---|
| `⌘K` / `Ctrl+K` | Focus search |
| `N` | New appointment |
| `P` | New patient |
| `T` | Today view |
| `Esc` | Close modal |
| `Enter` | Submit form |

### 7.3 Patient Detail Page

```
┌────────────────────────────────────────────────────────────────────┐
│ Patient: John Smith (#42)                    [Edit] [New Visit +]  │
├────────────────────────────────────────────────────────────────────┤
│ [ Overview ] [ Odontogram ] [ Clinical ] [ Treatments ] [ Billing ]│
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│ Overview tab:                                                      │
│ ┌────────────┬──────────────────────┬─────────────────────────────┐│
│ │ Info       │ ⚠️ Allergies         │ Next Appointment            ││
│ │ Phone: ... │ • Penicillin (SEVERE)│ May 12, 10:00 AM            ││
│ │ DOB: ...   │ • Latex (mild)       │ Dr. Lee - RC #14            ││
│ └────────────┴──────────────────────┴─────────────────────────────┘│
│                                                                    │
│ Active Treatments: 2    Unpaid Invoices: $340                     │
│ Budgets Awaiting: 1     Last Visit: Apr 28                        │
└────────────────────────────────────────────────────────────────────┘
```

### 7.4 Odontogram Component

```
┌──────────────────────────────────────────────────────────┐
│ Odontogram - John Smith                    [History ▼]  │
├──────────────────────────────────────────────────────────┤
│       UPPER RIGHT                UPPER LEFT              │
│   18  17  16  15  14  13  12  11    21  22  23  24  25 │
│   ⚪  🔵  ⚪  ⚪  🔴  ⚪  ⚪  ⚪    ⚪  ⚪  ⚪  ⚪  ⚪  ⚪  │
│                                                        │
│   48  47  46  45  44  43  42  41    31  32  33  34  35 │
│   ⚪  ⚪  ⚪  ⚪  ⚪  ⚪  ⚪  ⚫    ⚪  ⚪  ⚪  ⚪  ⚪  ⚪  │
│       LOWER RIGHT                LOWER LEFT              │
├──────────────────────────────────────────────────────────┤
│ Selected: Tooth #14                                      │
│ [Healthy] [Caries] [Filling] [Crown] [RC] [Missing]     │
│ [Implant] [Bridge] [Extraction Planned]                  │
│ Surface: [ ] M  [ ] D  [x] O  [ ] B  [ ] L              │
│ Notes: [Visible decay on occlusal_________]  [Save]     │
└──────────────────────────────────────────────────────────┘
```

Legend: ⚪ Healthy | 🔴 Caries | 🔵 Filling | 🟡 Crown | 🟣 Root Canal | ⚫ Missing | 🟢 Implant | 🟡 Bridge

### 7.5 Clinical Timeline Component

```
┌──────────────────────────────────────────────────────────────┐
│ Clinical History - John Smith                 [+ New Record] │
├──────────────────────────────────────────────────────────────┤
│ May 06, 2025 - Dr. Lee                                       │
│ Complaint: Pain in lower right molar                         │
│ Findings: Caries on #46, deep penetration                    │
│ Diagnosis: Deep caries #46, possible pulp involvement        │
│ Treatment: Temporary filling placed, root canal recommended  │
│ Follow-up: Return in 1 week for RC phase 1                   │
│ [View Odontogram Changes] [View Attachments (2)]            │
├──────────────────────────────────────────────────────────────┤
│ Apr 28, 2025 - Dr. Patel                                     │
│ Complaint: Routine cleaning                                  │
│ Findings: Plaque buildup, early caries on #14                │
│ Treatment: Prophylaxis, oral hygiene instructions            │
│ Follow-up: 6 months                                          │
├──────────────────────────────────────────────────────────────┤
│ ...                                                          │
└──────────────────────────────────────────────────────────────┘
```

---

## 8. Background Workers

| Worker | Frequency | Purpose |
|---|---|---|
| Notification scheduler | Every 1 min | Create reminders for upcoming appointments |
| Recall scanner | Daily 08:00 | Flag patients due for 6mo cleaning |
| Overdue invoice scanner | Daily 09:00 | Flag + notify overdue invoices |
| Waitlist auto-fill | Every 5 min | Match cancellations to waitlist |
| Claim status checker | Daily 10:00 | Check pending insurance claims for updates |
| Budget expiry checker | Daily 07:00 | Flag expired budgets for follow-up |

---

## 9. Security

- JWT access tokens (15 min) + refresh tokens (7 days)
- Password hashing: bcrypt cost 12
- httpOnly cookies for token storage
- Prepared statements for all SQL (no injection)
- CORS restricted to frontend origin only
- Rate limiting on auth endpoints
- File upload validation (size, type) for attachments
- Audit log tracks all CRUD operations

### Role Permissions

| Resource | Admin | Dentist | Receptionist | Hygienist |
|---|---|---|---|---|
| Users | CRUD | Read own | None | None |
| Appointments | CRUD | Read own, update status | CRUD | Read assigned |
| Patients | CRUD | CRUD | CRUD | Read assigned |
| Clinical records | CRUD | CRUD | Read | Read assigned |
| Odontogram | CRUD | CRUD | Read | Read |
| Treatments | CRUD | CRUD | Read | Read |
| Budgets | CRUD | CRUD | CRUD | None |
| Invoices | CRUD | Read own | CRUD | None |
| Insurance claims | CRUD | Read | CRUD | None |
| AI features | All | Search, schedule | All | Search |
| Analytics | All | Read own stats | Read | None |

---

## 10. Configuration

```env
PORT=8080
DB_PATH=./data/colk.db
JWT_SECRET=your-secret-key
JWT_EXPIRY=15m
REFRESH_TOKEN_EXPIRY=168h

OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.2
AI_FALLBACK_ENABLED=true

NOSHOW_THRESHOLD=70
UPLOAD_DIR=./data/uploads
MAX_UPLOAD_SIZE=10485760

VITE_API_URL=http://localhost:8080/api
```

---

## 11. Revenue Metrics

| KPI | Calculation |
|---|---|
| Chair utilization | (booked hours / available hours) × 100 |
| Revenue per visit | Total revenue / completed appointments |
| No-show rate | No-shows / total scheduled |
| Collection rate | Paid invoices / total invoices |
| Patient retention | Returning patients / total patients |
| Case acceptance rate | Approved treatments / proposed treatments |
| Avg treatment value | Total treatment revenue / completed treatments |
| Insurance collection rate | Claim payments / claims submitted |

### AI Revenue Impact Targets

| Feature | Target |
|---|---|
| Smart scheduling | +15% utilization |
| No-show prediction | -30% no-show rate |
| Billing code assistant | -40% claim rejections |
| Recall automation | +25% return rate |
| Odontogram-driven treatment | +30% case discovery |
| Budget transparency | +25% case acceptance |

---

## 12. Implementation Phases

### Phase 1 (Week 1-2): Core Foundation
- [ ] Database schema + migrations (all tables)
- [ ] Auth system (login, JWT, middleware)
- [ ] Patient CRUD + allergies/conditions/medications
- [ ] Staff management + schedules
- [ ] Appointment CRUD + calendar view
- [ ] Basic frontend shell + layout

### Phase 2 (Week 3): Dental Clinical Core
- [ ] Odontogram API + visual chart component (clickable, per-surface)
- [ ] Odontogram history tracking
- [ ] Clinical records (visit notes form + timeline)
- [ ] Attachments upload (X-rays, photos)
- [ ] Patient detail page with tabs

### Phase 3 (Week 4): Treatment & Revenue Engine
- [ ] Treatment plans + phases API + UI
- [ ] Budgets + line items API + UI
- [ ] Billing expanded (invoices + insurance + payment plans)
- [ ] Insurance claims tracking
- [ ] Revenue dashboard (KPIs, charts)
- [ ] Notification system + background workers

### Phase 4 (Week 5): AI Integration
- [ ] AI provider abstraction (OpenAI + Ollama hybrid)
- [ ] NLP search (across patients, appointments, odontogram)
- [ ] No-show prediction model
- [ ] Billing code assistant (ADA codes from clinical notes + odontogram)
- [ ] Smart scheduling suggestions
- [ ] Analytics + insights

### Phase 5 (Week 6): Polish & Performance
- [ ] Keyboard shortcuts
- [ ] Optimistic UI updates
- [ ] Loading states + error boundaries
- [ ] File upload progress indicators
- [ ] Pagination + virtual scrolling for large lists

### Phase 6 (Week 7): Testing & Production Readiness
- [ ] Backend unit tests (table-driven)
- [ ] Integration tests (API + DB)
- [ ] Frontend component tests
- [ ] E2E tests (Playwright)
- [ ] Seed data + demo mode
- [ ] Deployment configuration
- [ ] Documentation

---

## 13. Error Handling

### 13.1 API Error Format

```json
{
  "error": {
    "code": "APPOINTMENT_CONFLICT",
    "message": "Dentist already has an appointment at this time",
    "details": {
      "existing_appointment_id": 42
    }
  }
}
```

### 13.2 Error Codes

| Code | HTTP Status | Description |
|---|---|---|
| `INVALID_CREDENTIALS` | 401 | Wrong username/password |
| `TOKEN_EXPIRED` | 401 | JWT expired |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `APPOINTMENT_CONFLICT` | 409 | Time slot already booked |
| `PATIENT_HAS_APPOINTMENTS` | 409 | Cannot delete patient with bookings |
| `TOOTH_STATUS_CONFLICT` | 409 | Tooth already has this status |
| `BUDGET_EXPIRED` | 410 | Budget past valid_until date |
| `CLAIM_ALREADY_SUBMITTED` | 409 | Claim cannot be modified |
| `AI_UNAVAILABLE` | 503 | All AI providers down (degrade gracefully) |
| `FILE_TOO_LARGE` | 413 | Upload exceeds MAX_UPLOAD_SIZE |
| `INVALID_FILE_TYPE` | 400 | File type not allowed |

---

## 14. Testing Strategy

### Backend (Go)

| Type | Scope | Tool |
|---|---|---|
| Unit | Each pkg/* service | `go test` with table-driven tests |
| Integration | API handlers + DB | httptest + in-memory SQLite |
| E2E | Full workflow | Custom test scripts |

### Frontend (React)

| Type | Scope | Tool |
|---|---|---|
| Unit | Components | Vitest + Testing Library |
| Integration | API hooks | MSW (mock service worker) |
| E2E | User flows | Playwright |

### Critical Test Scenarios

1. **Odontogram:** Click tooth → change status → verify history recorded → undo changes
2. **Treatment flow:** Create treatment → approve → schedule phases → complete → auto-invoice
3. **Budget flow:** Create budget from treatment → send → accept → schedule
4. **No-show flow:** High-risk appointment → extra reminders → cancellation → waitlist fill
5. **Insurance flow:** Invoice → create claim → submit → approved → payment recorded
6. **Auth flow:** Login → token expiry → refresh → forbidden access attempt

---

## 15. File Upload & Attachments

### Supported Types
- X-rays: `.png`, `.jpg`, `.dcm` (DICOM)
- Photos: `.png`, `.jpg`
- Documents: `.pdf`
- Scans: `.png`, `.jpg`, `.pdf`

### Storage
- Local filesystem (MVP): `./data/uploads/{year}/{month}/{uuid}.{ext}`
- Path stored in DB `attachments.file_path`
- Served via Go static file handler with auth middleware

### Limits
- Max size: 10MB per file (configurable via `MAX_UPLOAD_SIZE`)
- Max files per appointment: 10

---

## 16. Data Integrity Rules

| Rule | Enforcement |
|---|---|
| Cannot double-book dentist | DB constraint + service check |
| Cannot delete patient with appointments | FK RESTRICT |
| Cannot delete treatment with phases | DB trigger |
| Odontogram changes always logged | Trigger → odontogram_history |
| Invoice auto-generated on treatment phase completion | Service logic |
| Budget total = sum of line items | Service validation |
| Payment plan remaining = total - sum(payments) | Service validation |
| Allergies shown on every patient view | Frontend always fetches |

---

## 17. ADA Code Reference (Common Codes)

| Code | Description | Typical Cost |
|---|---|---|
| D0120 | Periodic oral evaluation | $50-80 |
| D0210 | Full mouth X-rays | $100-200 |
| D0274 | Bitewing X-rays (4) | $60-100 |
| D1110 | Prophylaxis - adult | $100-150 |
| D1206 | Topical fluoride | $30-50 |
| D2140 | Amalgam filling (1 surface) | $150-250 |
| D2391 | Composite filling (1 surface) | $200-300 |
| D2740 | Crown - porcelain/ceramic | $1000-1500 |
| D2750 | Crown - porcelain fused to metal | $900-1400 |
| D3310 | Root canal - anterior | $600-900 |
| D3320 | Root canal - premolar | $700-1000 |
| D3330 | Root canal - molar | $900-1400 |
| D4341 | Periodontal scaling (quadrant) | $200-350 |
| D7140 | Extraction - erupted tooth | $150-300 |
| D7210 | Extraction - surgical | $300-500 |
| D6010 | Implant body | $1500-2500 |

---

## 18. FDI Tooth Numbering Reference

```
        UPPER RIGHT         UPPER LEFT
   18  17  16  15  14  13  12  11 | 21  22  23  24  25  26  27  28
   ----------------------------------------------------------------
   ----------------------------------------------------------------
   48  47  46  45  44  43  42  41 | 31  32  33  34  35  36  37  38
        LOWER RIGHT         LOWER LEFT

Quadrants: 1=UR, 2=UL, 3=LL, 4=LR
Tooth positions (per quadrant): 1=central incisor → 8=third molar
```
