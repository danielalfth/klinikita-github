# Sprint 1 Planning - Fondasi & Setup

## Periode
4 Mei - 7 Mei 2026

## Tujuan
Membangun fondasi proyek dengan setup repository, inisialisasi frontend dan backend, serta implementasi authentication dasar.

## Task Breakdown

### Frontend Setup (Ashar)
- [x] Initialize Vite React project
- [x] Install dependencies (react-router-dom, axios, socket.io-client, react-hot-toast)
- [x] Setup project structure dan configuration
- [x] Create design system (CSS components, tokens)
- [x] Implement AuthContext with JWT

### Backend Setup (Zaidan)
- [x] Initialize Express server
- [x] Setup database connection (Neon PostgreSQL)
- [x] Create database schema
- [x] Implement authentication endpoints
- [x] Setup middleware (auth, role-based access)

### Database (Justin)
- [x] Design schema untuk users, doctors, schedules, patients, queues, medical_records
- [x] Create Prisma schema
- [x] Setup seed data (admin account, doctors, schedules)

### Login Feature (Ali)
- [x] Create LoginPage component
- [x] Setup API service layer
- [x] Integrate authentication flow

### Documentation (Daniel)
- [x] Sprint 1 Planning
- [x] Sprint 1 Review & Retrospective

## Dependencies Added

### Frontend
```json
"react-router-dom": "^6.x",
"axios": "^1.x",
"socket.io-client": "^4.x",
"react-hot-toast": "^2.x"
```

### Backend
```json
"jsonwebtoken": "^9.x",
"bcryptjs": "^2.x",
"uuid": "^9.x",
"socket.io": "^4.x",
"@prisma/client": "^5.x"
```

## Definition of Done
- Semua code sudah di-push ke branch masing-masing
- Semua endpoint berjalan dengan baik
- Database sudah terbentuk dengan seed data
- JWT authentication sudah functional
- Frontend dan backend sudah terhubung

## Catatan Penting
- Role-based access control harus diterapkan sejak awal
- Socket.io akan digunakan untuk real-time queue updates di Sprint 2
- Setup environment variables untuk database connection
