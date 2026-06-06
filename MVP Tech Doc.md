# 🚀 Life-Log X MVP Technical Documentation

## 📌 Objective
To build a minimum viable product (MVP) for secure document storage with emergency and nominee access features.

---

## 🧩 Core Features (MVP)

- User Authentication (Signup/Login)
- Secure Document Upload
- Document Encryption & Storage
- Nominee Addition
- Legacy Request System
- Emergency QR Access

---

## 🛠 Tech Stack

### Frontend
- React.js
- Tailwind CSS

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### Security
- JWT Authentication
- Bcrypt
- AES-256 Encryption

### File Storage
- Local Storage (MVP)

---

## 📂 Modules

### 1. Authentication Module
- User registration
- Login with JWT
- Password hashing

---

### 2. Document Management
- Upload documents
- Encrypt files
- Store metadata

---

### 3. Nominee Module
- Add nominee
- Set permissions
- Store nominee data

---

### 4. Legacy Request Module
- Public request page
- Upload death certificate
- Admin verification flow

---

### 5. Emergency Access Module
- Generate QR code
- Limited public data access

---

## 🔄 Workflow

1. User logs in
2. Uploads documents
3. Adds nominee
4. Nominee requests access
5. Admin verifies request
6. Access granted (time-limited)

---

## 🔐 Security Considerations

- Encrypted file storage
- Role-based access control
- Token-based authentication
- Activity logging

---

## 📈 Future Enhancements

- Cloud storage (AWS S3)
- AI form automation
- Mobile app support
- Biometric authentication
- Blockchain verification