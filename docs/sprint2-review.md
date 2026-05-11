# Sprint 2 Review - Fitur Inti

## Periode: 8 Mei - 12 Mei 2026

## Pencapaian

✅ **Frontend - Landing & Ticket (Ashar)**
- Landing page dengan clinic info section
- Doctor schedule table dengan day filter tabs
- Take-ticket buttons untuk poli umum dan poli gigi
- Ticket page dengan real-time status card dan glow effect
- Download PDF button untuk ticket
- useSocket custom hook untuk queue status_changed listener

✅ **Frontend - Admin Dashboard (Ali)**
- Admin dashboard dengan tab navigation
- Antrean dan rekam medis tabs
- Queue card list dengan action buttons
- Patient identification modal dengan NIK search
- New patient form di identification modal
- Doctor assign step dalam modal

✅ **Frontend - Doctor Dashboard (Daniel)**
- Doctor dashboard scaffold dengan on-off shift badge
- Queue list tab untuk pending patients
- Patient queue cards dengan keluhan display
- Panggil, masuk, periksa buttons
- Examination modal dengan input rekam medis tab
- Dynamic drug list di examination form
- Sprint 2 review & retrospective documentation

✅ **Backend - Queue Management (Zaidan)**
- Queue controller dengan 6 endpoints
- takeTicket, getStatus, call, skip, recall, assign, complete
- Socket.io integration untuk real-time updates
- Patient search dan create endpoints
- Admin routes mounting

✅ **Backend - Medical Record & PDF (Justin)**
- Medical record CRUD controller
- Doctor-scoped access restriction
- PDF prescription generator dengan pdfkit
- Doctor routes dengan JWT & role protection
- Integration dengan examination flow

## Metrics
- **Commits**: 15 commits total
- **Features**: 7 major features implemented
- **API Endpoints**: 12+ endpoints created
- **Real-time Events**: 5+ Socket.io events

## Issues & Resolutions
- Skip action double-click issue resolved dengan debouncing
- Medical record access control fixed untuk doctor-only visibility
- Socket.io event broadcasting optimized untuk performance

## Sprint Velocity
- Sprint 1: 17 commits
- Sprint 2: 15 commits
- Throughput: Maintained

## Sign Off
- Sprint 2 COMPLETED ✅
- Ready untuk Sprint 3 (Testing & Finalization)
