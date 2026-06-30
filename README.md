# 🏥 Hospital Platform

A comprehensive, full-stack hospital management system built with **Next.js 16**, **React 19**, **TypeScript**, and **Prisma**. This platform streamlines hospital operations including appointment scheduling, patient management, doctor workflows, lab testing, billing, and more.

---

## ✨ Features

### 👥 User Roles
- **Admin** — Full system management, user oversight, reporting
- **Doctor** — Manage appointments, write prescriptions, view patient history
- **Patient** — Book appointments, view medical records, track lab results
- **Public** — Browse departments, submit inquiries

### 📅 Appointments
- Online & in-clinic appointment booking
- Token-based queue management
- Doctor schedule management
- Appointment status tracking (Pending, Confirmed, In Progress, Completed, Cancelled)

### 👨‍⚕️ Doctor Management
- Doctor profiles with specialization, qualifications, and consultation fees
- Department-based organization
- Availability management (online/in-clinic)
- Prescription writing with medicine details

### 🧪 Lab & Diagnostics
- Lab test catalog with pricing
- Lab order management
- Test result publishing
- Integration with appointments and billing

### 💰 Billing & Invoicing
- Invoice generation for appointments and lab orders
- Payment status tracking
- Financial reporting

### 🔐 Security & Authentication
- Role-based access control (RBAC)
- JWT-based authentication with NextAuth
- OTP verification for secure actions
- Audit logging for all critical operations
- Password change enforcement

### 🤖 AI & Automation
- AI-powered chatbot for patient assistance
- Voice agent integration (Python-based)
- Smart notifications

### 📊 Dashboard & Analytics
- Role-specific dashboards
- Charts and visualizations
- Real-time queue status
- Department-wise statistics

---

## 🛠️ Tech Stack

| Layer          | Technology                                      |
| -------------- | ----------------------------------------------- |
| **Frontend**   | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| **Backend**    | Next.js API Routes, Prisma ORM                  |
| **Database**   | PostgreSQL 16                                   |
| **Auth**       | NextAuth v4, JWT, bcrypt                        |
| **UI**         | Lucide React, Framer Motion, Sonner (toasts)    |
| **Forms**      | React Hook Form, Zod                            |
| **State**      | Zustand                                         |
| **Voice**      | LiveKit, Python voice agent                     |
| **Container**  | Docker & Docker Compose                         |

---

## 📁 Project Structure

```
hospital-platform/
├── prisma/                  # Database schema, migrations & seeds
│   ├── schema.prisma        # Prisma schema (all models)
│   ├── seed.ts              # Database seeder
│   └── migrations/          # Migration history
├── src/
│   ├── app/                 # Next.js App Router pages
│   │   ├── (admin)/         # Admin dashboard & management
│   │   ├── (auth)/          # Login, register, OTP pages
│   │   ├── (doctor)/        # Doctor workspace
│   │   ├── (patient)/       # Patient portal
│   │   ├── (public)/        # Public pages (home, about, contact)
│   │   ├── api/             # API route handlers
│   │   └── dashboard/       # Shared dashboard
│   ├── components/          # Reusable UI components
│   │   ├── admin/           # Admin-specific components
│   │   ├── doctor/          # Doctor-specific components
│   │   ├── patient/         # Patient-specific components
│   │   ├── ui/              # Base UI primitives
│   │   ├── forms/           # Form components
│   │   ├── tables/          # Data tables
│   │   ├── charts/          # Chart components
│   │   ├── modals/          # Modal dialogs
│   │   └── layout/          # Layout components
│   ├── features/            # Feature modules
│   │   ├── ai/              # AI chatbot & voice agent
│   │   ├── appointments/    # Appointment logic
│   │   ├── auth/            # Authentication logic
│   │   ├── billing/         # Invoicing & payments
│   │   ├── departments/     # Department management
│   │   ├── doctors/         # Doctor management
│   │   ├── lab/             # Lab tests & orders
│   │   ├── notifications/   # Notification system
│   │   ├── patients/        # Patient management
│   │   ├── queue/           # Queue management
│   │   └── reports/         # Reporting & analytics
│   ├── lib/                 # Shared utilities
│   │   ├── ai/              # AI service integrations
│   │   ├── auth/            # Auth helpers & middleware
│   │   ├── database/        # Database client & queries
│   │   ├── notifications/   # Notification services
│   │   ├── security/        # Security utilities
│   │   ├── validations/     # Zod schemas
│   │   └── utils/           # General utilities
│   ├── hooks/               # Custom React hooks
│   ├── types/               # TypeScript type definitions
│   ├── config/              # App configuration
│   ├── data/                # Static data & constants
│   ├── styles/              # Global styles
│   └── middleware.ts        # Next.js middleware (auth guards)
├── voice-agent/             # Python voice agent (LiveKit)
│   ├── agent.py
│   └── requirements.txt
├── docs/                    # Documentation
├── docker-compose.yml       # PostgreSQL container
└── docker-compose.livekit.yml  # LiveKit container
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 20+
- **Docker** (for PostgreSQL)
- **npm** or **yarn** or **pnpm**

### 1. Clone & Install

```bash
git clone <repository-url>
cd hospital-platform
npm install
```

### 2. Start PostgreSQL

```bash
docker compose up -d
```

This starts a PostgreSQL 16 container on port `5432` with:
- **User:** `postgres`
- **Password:** `password`
- **Database:** `hospital_platform`

### 3. Configure Environment

Create a `.env` file in the root directory:

```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/hospital_platform"
NEXTAUTH_SECRET="your-secret-key"
NEXTAUTH_URL="http://localhost:3000"
```

### 4. Run Migrations & Seed

```bash
npx prisma migrate dev
npm run db:seed
```

### 5. Start Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📦 Database Schema

The system uses **PostgreSQL** with **Prisma ORM**. Key models include:

| Model                  | Description                          |
| ---------------------- | ------------------------------------ |
| `User`                 | System users (all roles)             |
| `PatientProfile`       | Patient-specific data & MR number    |
| `DoctorProfile`        | Doctor details, specialization, fees |
| `Department`           | Hospital departments                 |
| `DoctorSchedule`       | Doctor availability & slots          |
| `Appointment`          | Patient appointments with token      |
| `MedicalRecord`        | Patient medical history              |
| `Prescription`         | Doctor prescriptions                 |
| `PrescriptionMedicine` | Individual medicine entries          |
| `LabTest`              | Lab test catalog                     |
| `LabOrder`             | Lab test orders                      |
| `LabOrderItem`         | Individual test items in an order    |
| `LabResult`            | Test results & file uploads          |
| `Invoice`              | Billing & payment records            |
| `AuditLog`             | Security audit trail                 |
| `OtpVerification`      | OTP codes for verification           |
| `Inquiry`              | Public contact inquiries             |
| `Notification`         | System notifications                 |

---

## 🧪 Available Scripts

| Command              | Description                    |
| -------------------- | ------------------------------ |
| `npm run dev`        | Start development server       |
| `npm run build`      | Build for production           |
| `npm run start`      | Start production server        |
| `npm run lint`       | Run ESLint                     |
| `npm run db:seed`    | Seed the database              |
| `npx prisma studio`  | Open Prisma data browser       |

---

## 🐳 Docker Services

### PostgreSQL (Required)
```bash
docker compose up -d
```

### LiveKit (Optional — for voice agent)
```bash
docker compose -f docker-compose.livekit.yml up -d
```

---

## 🤖 Voice Agent

The voice agent is a Python-based service using **LiveKit** for real-time voice communication. See the `voice-agent/` directory for setup instructions.

```bash
cd voice-agent
pip install -r requirements.txt
python agent.py
```

---

## 🔒 Security

- **Password Hashing:** bcrypt
- **Authentication:** NextAuth with JWT
- **OTP Verification:** Time-limited one-time passwords
- **Audit Logging:** All critical actions logged
- **Role-Based Access:** Middleware-enforced route protection
- **Password Change:** Enforced on first login

---

## 📄 Documentation

Additional documentation is available in the `docs/` directory:

- [Architecture](docs/architecture.md)
- [Database Schema](docs/database-schema.md)
- [Modules](docs/modules.md)
- [Security](docs/security.md)

---

## 🧰 Development

### Code Style
- TypeScript strict mode
- ESLint with Next.js config
- Tailwind CSS for styling
- Feature-based module organization

### Adding a New Feature
1. Create feature module in `src/features/`
2. Add API routes in `src/app/api/`
3. Create components in `src/components/`
4. Add validation schemas in `src/lib/validations/`
5. Update Prisma schema if needed
6. Run `npx prisma migrate dev`

---

## 📝 License

This project is private and proprietary.

---

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/)
- [Prisma](https://www.prisma.io/)
- [Tailwind CSS](https://tailwindcss.com/)
- [LiveKit](https://livekit.io/)