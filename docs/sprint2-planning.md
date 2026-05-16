# Sprint 2 Planning - Fitur Inti

## Periode
8 Mei - 12 Mei 2026

## Tujuan
Implementasi fitur core dari aplikasi: landing page, ticket system, queue management, admin dashboard, dan doctor dashboard.

## Task Breakdown

### Frontend Features (Ashar, Ali, Daniel)

**Ashar Firdaus:**
- Landing page dengan clinic info dan doctor schedule table
- Ticket page dengan real-time status
- Socket.io integration untuk queue updates

**Muhamad Ali Rohman:**
- Admin dashboard dengan queue management
- Patient identification modal
- Queue action buttons (call, skip, recall, assign)

**Daniel Alfatha:**
- Doctor dashboard dengan shift badge
- Queue list untuk doctor
- Examination modal dengan medical record input
- Dynamic drug list di examination

### Backend Features (Zaidan, Justin)

**Zaidan Ali Arroyan:**
- Queue controller (takeTicket, getStatus, call, skip, recall, assign, complete)
- Patient controller (search, create)
- Admin routes untuk queue management
- Socket.io emit pada queue status change

**Christopher Justin:**
- Medical record controller dengan doctor-scoped access
- PDF generator untuk prescription
- Doctor routes dengan access control
- Integration test preparation

## Definition of Done
- Semua fitur sudah functional
- Real-time updates bekerja dengan Socket.io
- Role-based access control implemented
- API endpoints tested
- UI responsive dan user-friendly

## Deliverables
- 10 feature commits
- 1 planning doc
- 2 review & retro docs
- 5 branches merged ke main

## Risk & Mitigation
- **Risk**: Real-time updates lag → **Mitigation**: Optimize Socket.io event handling
- **Risk**: Database N+1 queries → **Mitigation**: Use Prisma includes untuk optimization
