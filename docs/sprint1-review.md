# Sprint 1 Review - Fondasi & Setup

## Periode: 4 Mei - 7 Mei 2026

## Pencapaian

✅ **Frontend**
- Repository, gitignore, README sudah di-setup
- Vite React project terinialisasi dengan webpack config
- Design system dengan CSS components, tokens, glass effect
- AuthContext dengan JWT login/logout dan localStorage persistence
- LoginPage dengan email/password form dan staff portal redirect

✅ **Backend**
- Express server dengan CORS, JSON parser, dotenv
- Database connection dengan Neon PostgreSQL
- Prisma schema dengan 6 table (users, doctors, schedules, patients, queues, medical_records)
- Seed script untuk admin account dan doctor data
- Auth endpoints (login, register placeholder)
- Auth & Role middleware

✅ **Login Feature**
- LoginPage component dengan form validation
- API service layer dengan axios instance
- Queue, patient, record endpoints sudah dipersiapkan

## Metrics
- **Commits**: 17 commits total
- **Files Created**: 25+ files
- **Branches Created**: 5 feature branches (sprint1/ashar, sprint1/ali, sprint1/daniel, sprint1/zaidan, sprint1/justin)

## Issues & Resolutions
- Database schema diupdate untuk support medical_records dengan prescriptions
- JWT payload structure sudah didefinisikan dengan role field

## Sprint Retrospective

### Apa yang berjalan baik
- Setup frontend dan backend berjalan smooth
- Team coordination dalam pembagian task
- Database design yang fleksibel untuk future features

### Apa yang perlu diperbaiki
- Dokumentasi API endpoints perlu lebih lengkap
- Testing untuk auth flow belum dilakukan

### Action Items untuk Sprint 2
- Implement fitur utama (ticket, queue, admin dashboard)
- Setup testing framework
- Dokumentasi API lebih lengkap

## Sign Off
- Sprint 1 COMPLETED ✅
- Ready untuk Sprint 2
