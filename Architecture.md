# 🏗 Life-Log X Architecture

## Overview
Life-Log X is a secure digital citizen vault designed to store and manage personal documents with features like emergency access, nominee management, and AI automation.

---

## 🧱 System Architecture

### 1. Frontend Layer
- React.js
- Tailwind CSS
- Framer Motion

Handles:
- User Interface
- Form inputs
- Dashboard visualization

---

### 2. Backend Layer
- Node.js
- Express.js

Handles:
- API requests
- Business logic
- Authentication & authorization

---

### 3. Database Layer
- MongoDB (Atlas)

Stores:
- User data
- Documents metadata
- Nominee details
- Access requests

---

### 4. File Storage
- Local Storage (MVP)
- AWS S3 (Production)

Stores:
- Uploaded documents
- Certificates
- ID proofs

---

### 5. Security Layer
- JWT Authentication
- Bcrypt (Password hashing)
- AES-256 Encryption
- SHA-256 Hashing

Ensures:
- Secure login
- Data encryption
- Tamper detection

---

### 6. AI & Automation Layer
- Google Gemini API
- Playwright

Handles:
- AI form filling
- Data extraction & mapping

---

### 7. External Modules
- QR Code Generator (Emergency Access)
- Email/Notification Service

---

## 🔄 Data Flow

User → Frontend → Backend API → Database / Storage → Response → UI

---

## 🔐 Key Features in Architecture
- Role-based access control
- Secure document storage
- Nominee verification workflow
- Emergency QR access
- Audit logging system