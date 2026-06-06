# 🏗 System Design – Life-Log X

---

## 📌 1. Overview
Life-Log X is designed using a modular and scalable architecture to ensure secure document management, emergency access, and legacy handling.

---

## 🧱 2. High-Level Design

User → Frontend → Backend → Database / Storage

---

## 💻 3. Frontend Design

- Built with React + Tailwind
- Pages:
  - Login / Signup
  - Dashboard
  - Document Vault
  - Nominee Management
  - Legacy Request Page

---

## 🖥 4. Backend Design

- Node.js + Express
- REST API architecture

### Key APIs:
- Auth APIs (login/signup)
- Document APIs (upload/view/delete)
- Nominee APIs (add/manage)
- Legacy Request APIs
- Admin verification APIs

---

## 🗄 5. Database Design (MongoDB)

### Collections:
- Users
- Documents
- Nominees
- AccessRequests
- AuditLogs

---

## 📁 6. File Storage Design

- Stores:
  - Documents
  - Certificates
  - ID Proofs

- MVP: Local Storage  
- Production: AWS S3  

---

## 🔐 7. Security Design

- JWT Authentication
- Password hashing (bcrypt)
- AES-256 encryption for files
- SHA-256 hashing for integrity
- Role-based access control (RBAC)

---

## 🔄 8. Workflow Design

### Document Upload
User → Upload → Encrypt → Store → Save Metadata

### Legacy Request
Nominee → Submit Request → Admin Verify → Grant Access

---

## 🤖 9. AI System Design

- Input: User stored data
- Process: AI field mapping
- Output: Auto-filled forms

---

## 📊 10. Scalability

- Cloud deployment (AWS)
- Horizontal scaling possible
- Microservices upgrade (future)

---

## 🧠 11. Design Considerations

- Security-first approach  
- Modular architecture  
- Separation of concerns  
- Easy integration of new features  

---

## ✅ 12. Conclusion

The system design ensures a secure, scalable, and efficient platform for managing personal documents with advanced features like AI automation and legacy access control.