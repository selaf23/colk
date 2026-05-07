# Colk - Dental Clinic Appointment Manager
## Detailed Technical Specification v1

---

## 1. Overview

Colk is a revenue-optimized dental clinic appointment management system built with Go (backend) and React (frontend), enhanced with AI features. Designed around Unix philosophy: small, focused modules that compose into a powerful system.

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
│   │   │   ├── model.go             # Appointment struct + types
│   │   │   ├── service.go           # Business logic
│   │   │   └── repository.go        # SQLite queries
│   │   ├── patient/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── staff/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── billing/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── notification/
│   │   │   ├── model.go
│   │   │   ├── service.go
│   │   │   └── repository.go
│   │   ├── auth/
│   │   │   ├── jwt.go               # Token generation/validation
│   │   │   ├── middleware.go        # Auth middleware
│   │   │   └── password.go          # Hashing + verification
│   │   └── db/
│   │       ├── db.go                # Connection + pool
│   │       └── migrate.go           # Migration runner
│   │
│   ├── internal/
│   │   ├── ai/
│   │   │   ├── provider/
│   │   │   │   ├── provider.go      # Interface: Chat(), Embed()
│   │   │   │   ├── openai.go        # Cloud provider
│   │   │   │   └── ollama.go        # Local provider
│   │   │   └── features/
│   │   │       ├── search.go        # NLP → SQL
│   │   │       ├── noshow.go        # Risk prediction
│   │   │       ├── codes.go         # ADA code suggestion
│   │   │       ├── scheduler.go     # Smart slot suggestion
│   │   │       └── analytics.go     # Forecast + insights
│   │   ├── config/
│   │   │   └── config.go            # Env loading + validation
│   │   ├── http/
│   │   │   ├── router.go            # Route registration
│   │   │   ├── handlers/
│   │   │   │   ├── appointment.go
│   │   │   │   ├── patient.go
│   │   │   │   ├── staff.go
│   │   │   │   ├── billing.go
│   │   │   │   ├── auth.go
│   │   │   │   ├── ai.go
│   │   │   │   └── search.go
│   │   │   └── middleware/
│   │   │       ├── auth.go
│   │   │       ├── logging.go
│   │   │       ├── cors.go
│   │   │       └── recovery.go
│   │   └── worker/
│   │       ├── worker.go            # Job scheduler
│   │       ├── notifications.go     # Reminder dispatcher
│   │       └── noshow.go            # No-show scanner
│   │
│   ├── migrations/
│   │   └── 001_init.sql
│   ├── go.mod
│   └── go.sum
│
├── client/                          # React Frontend
│   ├── src/
│   │   ├── api/                     # API client layer
│   │   │   ├── client.ts            # Axios/fetch wrapper
│   │   │   ├── appointments.ts
│   │   │   ├── patients.ts
│   │   │   ├── staff.ts
│   │   │   ├── billing.ts
│   │   │   ├── auth.ts
│   │   │   └── ai.ts
│   │   ├── components/
│   │   │   ├── Calendar.tsx         # Main calendar view
│   │   │   ├── AppointmentForm.tsx  # Create/edit modal
│   │   │   ├── PatientList.tsx
│   │   │   ├── StaffSchedule.tsx
│   │   │   ├── InvoicePanel.tsx
│   │   │   ├── NotificationBell.tsx
│   │   │   ├── AISearchBar.tsx      # NLP search bar
│   │   │   ├── NoshowBadge.tsx      # Risk indicator
│   │   │   ├── BillingCodePicker.tsx
│   │   │   ├── RevenueDashboard.tsx
│   │   │   └── Layout.tsx           # Shell with sidebar
│   │   ├── pages/
│   │   │   ├── Login.tsx
│   │   │   ├── Dashboard.tsx        # Today's schedule + revenue
│   │   │   ├── Appointments.tsx
│   │   │   ├── Patients.tsx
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
│   │   │   ├── staff.ts
│   │   │   ├── billing.ts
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

### 3.1 Tables

```sql
-- Users (all staff with role-based access)
CREATE TABLE users (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    username      TEXT    NOT NULL UNIQUE,
    password_hash TEXT    NOT NULL,
    role          TEXT    NOT NULL CHECK(role IN ('admin', 'dentist', 'receptionist')),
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

-- Invoices
CREATE TABLE invoices (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    appointment_id INTEGER NOT NULL REFERENCES appointments(id) ON DELETE RESTRICT,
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

-- In-app notifications
CREATE TABLE notifications (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id        INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    appointment_id INTEGER REFERENCES appointments(id) ON DELETE SET NULL,
    message        TEXT    NOT NULL,
    type           TEXT    NOT NULL CHECK(type IN ('reminder', 'cancellation', 'payment_due', 'noshow_alert', 'recall')),
    is_read        INTEGER NOT NULL DEFAULT 0,
    scheduled_at   DATETIME NOT NULL,
    sent_at        DATETIME,
    created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Waitlist (for auto-filling cancellations)
CREATE TABLE waitlist (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id  INTEGER NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    preferred_start DATETIME,
    preferred_end   DATETIME,
    procedure   TEXT,
    priority    INTEGER NOT NULL DEFAULT 0,
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Treatment plans (for revenue tracking)
CREATE TABLE treatment_plans (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id     INTEGER NOT NULL REFERENCES patients(id) ON DELETE RESTRICT,
    dentist_id     INTEGER NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    procedure      TEXT    NOT NULL,
    ada_code       TEXT,
    estimated_cost REAL    NOT NULL,
    status         TEXT    NOT NULL DEFAULT 'proposed'
                       CHECK(status IN ('proposed', 'accepted', 'scheduled', 'completed', 'declined')),
    notes          TEXT,
    created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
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

-- Indexes
CREATE INDEX idx_appointments_start ON appointments(start_time);
CREATE INDEX idx_appointments_status ON appointments(status);
CREATE INDEX idx_appointments_patient ON appointments(patient_id);
CREATE INDEX idx_appointments_dentist ON appointments(dentist_id);
CREATE INDEX idx_notifications_user ON notifications(user_id, is_read);
CREATE INDEX idx_notifications_scheduled ON notifications(scheduled_at, sent_at);
CREATE INDEX idx_invoices_status ON invoices(status);
CREATE INDEX idx_treatment_plans_status ON treatment_plans(status);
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
  Response: { "id": 1, "username": "...", "role": "admin", ... }
```

### 4.2 Appointments

```
GET    /api/appointments                # List with filters
POST   /api/appointments                # Create
GET    /api/appointments/:id            # Detail
PUT    /api/appointments/:id            # Update
DELETE /api/appointments/:id            # Cancel
GET    /api/appointments/conflicts      # Check slot conflicts
```

### 4.3 Patients

```
GET    /api/patients                    # List with search
POST   /api/patients                    # Create
GET    /api/patients/:id                # Detail with history
PUT    /api/patients/:id                # Update
DELETE /api/patients/:id                # Delete (if no bookings)
GET    /api/patients/:id/history        # Full history
```

### 4.4 Staff

```
GET    /api/staff                       # List all staff
GET    /api/staff/:id/schedule          # Weekly schedule
PUT    /api/staff/:id/schedule          # Update availability
```

### 4.5 Billing

```
POST   /api/invoices                    # Create invoice
GET    /api/invoices                    # List with filters
GET    /api/invoices/:id                # Detail
PUT    /api/invoices/:id/status         # Update status (paid/overdue)
```

### 4.6 AI Features

```
POST   /api/ai/schedule/suggest         # Smart slot suggestions
GET    /api/search?q=...                # NLP search
GET    /api/ai/noshow/predict           # No-show risk score
POST   /api/ai/billing/suggest-codes    # ADA code suggestions
GET    /api/ai/analytics/forecast       # Revenue forecast
GET    /api/ai/analytics/insights       # Actionable insights
```

### 4.7 Notifications

```
GET    /api/notifications               # List user notifications
PUT    /api/notifications/:id/read      # Mark read
PUT    /api/notifications/read-all      # Mark all read
```

### 4.8 Waitlist

```
POST   /api/waitlist                    # Add patient to waitlist
GET    /api/waitlist                    # List waitlist
DELETE /api/waitlist/:id                # Remove from waitlist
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

### 5.2 Patient Visit — Maximize revenue/visit

**Pre-visit:** AI shows dentist overdue treatments, patient history
**During visit:** AI flags "X-ray overdue (14mo)", "3 untreated cavities"
**Checkout:** Auto-invoice + AI billing codes + auto-schedule next visit

**Revenue impact:** +20% revenue/visit

### 5.3 No-Show Prevention

**Creation:** Risk score calculated, high-risk gets 48hr + 24hr reminders
**Cancellation:** Auto-contact waitlist patients, AI suggests best fill
**Result:** -$50K+/year saved from recovered slots

### 5.4 Billing & Collections

**Completion:** Invoice auto-generated, AI suggests ADA codes
**Daily scan:** Overdue invoices flagged, notifications created
**Result:** -40% unpaid invoices

### 5.5 Patient Retention

**Weekly scan:** 6mo cleaning reminders, win-back for inactive >6mo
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

Input: `"show john smith appointments next tuesday"` → AI extracts entity/date → SQL → results

### 6.3 No-show Prediction

Logistic regression (local, no AI needed) using: past no-show rate, day of week, time, days until, patient tenure → score 0-100

### 6.4 Billing Code Assistant

AI parses procedure notes → returns ADA codes with confidence scores

### 6.5 Smart Scheduling

AI analyzes dentist schedules, existing appointments, patient preferences → returns top 3 slots with reasoning

### 6.6 Analytics

Time-series forecast + AI-generated natural language insights from data patterns

---

## 7. Frontend

### 7.1 Layout

```
┌─────────────────────────────────────────────────────────────────┐
│ Colk  │ 🔍 Cmd+K Search...              │ 🔔 3 │ 👤 Dr. Lee ▼ │
├───────┼─────────────────────────────────────────────────────────┤
│ Today │  MAIN CONTENT AREA                                      │
│ Week  │  (Dashboard, Calendar, Patients, Staff, Billing)        │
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

---

## 8. Background Workers

| Worker | Frequency | Purpose |
|---|---|---|
| Notification scheduler | Every 1 min | Create reminders for upcoming appointments |
| Recall scanner | Daily 08:00 | Flag patients due for 6mo cleaning |
| Overdue invoice scanner | Daily 09:00 | Flag + notify overdue invoices |
| Waitlist auto-fill | Every 5 min | Match cancellations to waitlist |

---

## 9. Security

- JWT access tokens (15 min) + refresh tokens (7 days)
- Password hashing: bcrypt cost 12
- httpOnly cookies for token storage
- Prepared statements for all SQL
- CORS restricted to frontend origin
- Rate limiting on auth endpoints

### Role Permissions

| Resource | Admin | Dentist | Receptionist |
|---|---|---|---|
| Users | CRUD | Read own | None |
| Appointments | CRUD | Read own, update status | CRUD |
| Patients | CRUD | Read assigned | CRUD |
| Invoices | CRUD | Read own | CRUD |
| AI features | All | Search, schedule | All |
| Analytics | All | None | Read |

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

### AI Revenue Impact Targets

| Feature | Target |
|---|---|
| Smart scheduling | +15% utilization |
| No-show prediction | -30% no-show rate |
| Billing code assistant | -40% claim rejections |
| Recall automation | +25% return rate |

---

## 12. Implementation Phases

**Phase 1 (Week 1-2):** Core — DB, auth, patients, staff, appointments, basic frontend
**Phase 2 (Week 3):** Revenue — billing, waitlist, treatment plans, revenue dashboard, notifications
**Phase 3 (Week 4):** AI — provider abstraction, NLP search, no-show prediction, billing codes, smart scheduling, analytics
**Phase 4 (Week 5):** Polish — keyboard shortcuts, performance, testing, docs

---

## 13. Error Handling

All API errors return:
```json
{
  "error": {
    "code": "APPOINTMENT_CONFLICT",
    "message": "Dentist already has an appointment at this time",
    "details": { "existing_appointment_id": 42 }
  }
}
```

Key error codes: `INVALID_CREDENTIALS`, `TOKEN_EXPIRED`, `FORBIDDEN`, `NOT_FOUND`, `APPOINTMENT_CONFLICT`, `AI_UNAVAILABLE`

---

## 14. Testing Strategy

### Backend (Go)

| Type | Scope | Tool |
|---|---|---|
| Unit | Each pkg/* service | `go test` with table-driven tests |
| Integration | API handlers + DB | httptest + test DB |
| E2E | Full workflow | Custom test scripts |

### Frontend (React)

| Type | Scope | Tool |
|---|---|---|
| Unit | Components | Vitest + Testing Library |
| Integration | API hooks | MSW (mock service worker) |
| E2E | User flows | Playwright |
