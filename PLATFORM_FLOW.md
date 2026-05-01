# LifeLine Bharat - Platform Architecture & Flow Guide

**Version**: 1.0  
**Last Updated**: March 2026  
**Trademark**: LifeLine Bharat™ (Class 9, 35, 44)

---

## 📋 Table of Contents

1. [Platform Overview](#platform-overview)
2. [User Personas & Flows](#user-personas--flows)
3. [Feature Architecture](#feature-architecture)
4. [Technical Stack](#technical-stack)
5. [Navigation Structure](#navigation-structure)
6. [Key Workflows](#key-workflows)
7. [Design System](#design-system)

---

## 🏥 Platform Overview

**LifeLine Bharat** is a comprehensive healthcare ecosystem connecting:
- **Patients**: Access medical records, book appointments, find care
- **Doctors & Clinics**: Manage patient records, update medical data
- **Hospitals**: Upload diagnoses, prescriptions, clinical data linked to ABHA
- **Insurance Providers**: Verify claims through NHCX (National Health Claims Exchange)

---

## 👥 User Personas & Flows

### 1. **Patient Flow**

**Entry Point**: Homepage (`/`)
- Browse services
- Learn about ABHA
- Find doctors/hospitals

**Medical Records**: `/medical-records`
- View personal health records
- Share records with healthcare providers
- Track medical history (prescriptions, lab reports, discharge summaries)

**ABHA Management**: `/abha`
- Connect/disconnect ABHA (Ayushman Bharat Health Account)
- View health records linked to ABHA
- Track records count by type (prescriptions, lab reports, consultations, discharges)

**Find Care**: `/find-care`
- Search by specialty (Cardiology, Oncology, Neurology, etc.)
- Filter by location
- View AI-recommended doctors/hospitals with "Why This Doctor?" explainers
- Success rates & patient data drive recommendations

**Services**:
- `/appointments`: Book doctor appointments
- `/pharmacy`: Order medicines
- `/lab-tests`: Book lab tests
- `/emergency`: Emergency services

---

### 2. **Hospital/Clinic Staff Flow**

**Entry Point**: `/business`

**Update Medical Records Panel** (`UpdateRecordsPanel.tsx`):
- Upload patient diagnosis with ICD-10 codes
- Add prescriptions with dosage & duration
- Upload lab reports & clinical notes
- Link records to patient's ABHA
- Track consent & verification status

**Features**:
- Patient ABHA lookup
- Diagnosis templates (ICD-10 coded)
- Prescription builder
- Document upload
- ABHA consent verification

---

### 3. **Insurance Provider Flow**

**Entry Point**: `/business` → NHCX Panel

**National Health Claims Exchange (NHCX Panel)** (`NHCXPanel.tsx`):
- Search patient claims by ABHA/Policy Number
- View full financial breakdown:
  - Room charges
  - Doctor fees
  - Surgery costs
  - Medicine expenses
- Policy coverage utilization bars
- Fraud risk scoring via ABHA cross-verification
- Claim timeline & status

**Actions**:
- Approve/deny claims
- Flag suspicious claims
- Export claim reports

---

## 🎯 Feature Architecture

### A. **Smart Specialty Search** (`FindCare.tsx`)
```
User Input (Specialty + Location)
    ↓
AI Recommendation Engine
    ↓
Database Query (Doctor/Hospital profiles)
    ↓
Success Rate Calculation (based on patient data)
    ↓
Ranking Algorithm
    ↓
"Why This Doctor?" Panel (explains selection)
    ↓
User Books Appointment
```

**Specialties Supported**:
- Cardiology
- Oncology
- Neurology
- General Surgery
- Orthopedics
- Gynecology
- Dermatology
- Pediatrics
- And more...

### B. **ABHA Integration** (`ABHA.tsx`)
```
Patient → Connect ABHA
    ↓
Verify ABHA Number + Address
    ↓
Link to LifeLine Bharat Account
    ↓
Sync Health Records (from hospitals)
    ↓
Share with Other Services
```

### C. **Medical Records Management** (`MedicalRecords.tsx`)
```
Patient Medical Records
    ├── By Hospital/Clinic
    ├── By Record Type (Prescriptions, Lab Reports, etc.)
    ├── By Date Range
    └── Share Functionality
```

### D. **Hospital Data Upload** (`UpdateRecordsPanel.tsx`)
```
Hospital Staff
    ↓
Select Patient (via ABHA)
    ↓
Upload Diagnosis + ICD-10 Code
    ↓
Add Prescriptions
    ↓
Upload Lab Reports/Notes
    ↓
Request ABHA Consent
    ↓
Sync to Patient's ABHA Profile
```

### E. **Insurance Claims Verification** (`NHCXPanel.tsx`)
```
Insurance Provider
    ↓
Search by ABHA/Policy Number
    ↓
View Claim Details + Medical Records
    ↓
Calculate Coverage & Liability
    ↓
Fraud Risk Scoring
    ↓
Approve/Flag/Deny Claim
    ↓
Export Report
```

---

## 🛠 Technical Stack

### Frontend
- **Framework**: React 18.3.1 + Vite
- **Language**: TypeScript
- **UI Components**: shadcn/ui
- **Styling**: Tailwind CSS 3.4.17
- **Routing**: React Router v6
- **State Management**: React Query (TanStack)
- **Icons**: Lucide React
- **Toast Notifications**: Sonner

### Backend Ready
- **Lovable Cloud** (when enabled):
  - PostgreSQL Database
  - Authentication (Email, Phone, Google, Apple)
  - File Storage
  - Edge Functions (serverless)

### Design System
- **Typography**:
  - Display: Space Grotesk (bold, futuristic)
  - Body: Inter (clean, readable)
  - Mono: JetBrains Mono
- **Colors**: Calming teal-green with blues and greens
- **Effects**: Glassmorphism, soft shadows, smooth transitions

---

## 🗺 Navigation Structure

```
LifeLine Bharat/
├── Home (/)
├── Patient Services
│   ├── Medical Records (/medical-records)
│   ├── ABHA (/abha)
│   ├── Find Care (/find-care)
│   ├── Appointments (/appointments)
│   ├── Pharmacy (/pharmacy)
│   ├── Lab Tests (/lab-tests)
│   └── Emergency (/emergency)
├── Business Portal (/business)
│   ├── Hospital Panel (Update Medical Records)
│   └── Insurance Panel (NHCX Claims)
└── Other
    └── Not Found (*) - 404 page
```

---

## 🔄 Key Workflows

### Workflow 1: Patient Connects ABHA & Receives Medical Records

1. Patient visits `/abha`
2. Enters ABHA number & address
3. Clicks "Connect ABHA"
4. ABHA profile shows:
   - Personal info
   - Connected health records count
   - Quick links to services
5. Hospital uploads records → automatically synced to patient's ABHA
6. Patient views all records in `/medical-records`

### Workflow 2: Hospital Uploads Patient Diagnosis

1. Hospital staff goes to `/business` → "Update Records" tab
2. Searches patient by ABHA
3. Fills in:
   - Diagnosis (with ICD-10 code)
   - Prescriptions (dosage, duration)
   - Lab reports & clinical notes
4. Requests ABHA consent from patient
5. Patient approves consent
6. Records sync to ABHA automatically
7. Patient can now share with other hospitals

### Workflow 3: Patient Finds Best Doctor by Specialty

1. Patient visits `/find-care`
2. Selects specialty (e.g., "Cardiology")
3. Enters location
4. System recommends top doctors/hospitals based on:
   - Success rates
   - Patient ratings
   - Availability
   - Distance
5. Clicks "Why This Doctor?" to see:
   - Success rate explanation
   - Patient testimonials
   - Specialization details
   - Awards & achievements
6. Books appointment directly

### Workflow 4: Insurance Verifies Claim via NHCX

1. Insurance provider logs into `/business` → "NHCX Claims" tab
2. Searches patient by ABHA or policy number
3. Views:
   - Medical records from hospital
   - Proposed claim amount
   - Itemized charges (room, doctor, surgery, medicine)
   - Policy coverage limits
   - Fraud risk score
4. Cross-verifies with ABHA medical data
5. Approves/flags/denies claim
6. Exports claim report

---

## 🎨 Design System

### Color Palette (HSL-based)
- **Primary**: Teal (172° 50% 32%) - Professional, calming
- **Secondary**: Blue-Gray (200° 45% 40%) - Trust, stability
- **Accent**: Green (145° 40% 42%) - Health, vitality
- **Background**: Warm cream (160° 15% 97%) - Soft, natural
- **Dark Mode**: Deep blue-black (200° 20% 6%) with elevated contrast

### Typography
- **Headings**: Space Grotesk (bold, futuristic)
- **Body**: Inter (clean, medical-professional)
- **Data/Code**: JetBrains Mono

### Components
- **Cards**: Soft shadows, rounded corners (0.75rem), gradient backgrounds
- **Buttons**: Teal primary, outline secondary variants
- **Inputs**: Clean borders, soft focus states
- **Modals/Dialogs**: Glassmorphism with backdrop blur
- **Loading States**: Animated spinners with brand colors
- **Animations**: Smooth transitions (0.3s cubic-bezier)

### Responsive Breakpoints
- Mobile: <640px
- Tablet: 640px - 1024px
- Desktop: >1024px

---

## 📦 File Structure

```
src/
├── components/
│   ├── business/
│   │   ├── BusinessPatientPanel.tsx
│   │   ├── UpdateRecordsPanel.tsx
│   │   └── NHCXPanel.tsx
│   ├── medical-records/
│   │   ├── CategoryDetailPanel.tsx
│   │   ├── HospitalDetailPanel.tsx
│   │   └── ShareRecordsDialog.tsx
│   ├── ui/ (shadcn components)
│   ├── Header.tsx
│   ├── HeroSection.tsx
│   ├── ServicesSection.tsx
│   ├── DoctorsSection.tsx
│   ├── SchemesSection.tsx
│   ├── FeaturesSection.tsx
│   ├── CTASection.tsx
│   └── Footer.tsx
├── pages/
│   ├── Index.tsx (homepage)
│   ├── MedicalRecords.tsx
│   ├── ABHA.tsx
│   ├── FindCare.tsx
│   ├── Appointments.tsx
│   ├── Pharmacy.tsx
│   ├── LabTests.tsx
│   ├── Emergency.tsx
│   ├── Business.tsx
│   └── NotFound.tsx
├── hooks/
│   ├── use-mobile.tsx
│   └── use-toast.ts
├── lib/
│   └── utils.ts
├── App.tsx
├── main.tsx
└── index.css
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm or bun package manager

### Installation
```bash
npm install
npm run dev
```

### Build
```bash
npm run build
```

### Preview
```bash
npm run preview
```

---

## 🔐 Trademark Information

**LifeLine Bharat™**
- **Class 9**: Data processing equipment, software
- **Class 35**: Business services, medical consultancy
- **Class 44**: Healthcare, medical services

---

## 📞 Support & Next Steps

**To Enable Backend Functionality**:
1. Enable Lovable Cloud (automatic database, auth, storage)
2. Set up authentication for patients & hospital staff
3. Create database tables for:
   - Doctors & Clinics
   - Patient Profiles
   - Medical Records
   - ABHA Accounts
   - Insurance Claims
   - Specialties & Recommendations

**To Deploy**:
1. Click "Publish" in Lovable editor
2. Connect custom domain (optional)
3. Configure authentication providers

---

*This document provides a comprehensive overview of LifeLine Bharat's architecture and user flows. For detailed implementation specs, refer to individual component files.*
