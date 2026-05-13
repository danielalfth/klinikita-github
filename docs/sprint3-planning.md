# Sprint 3 Planning - Finalisasi & Testing

## Periode
13 Mei - 17 Mei 2026

## Tujuan
Finalisasi aplikasi dengan bug fixes, performance optimization, comprehensive testing, dan production-ready documentation.

## Task Breakdown

### Frontend Refinement (Ashar, Ali, Daniel)

**Ashar Firdaus:**
- Fix: Closed poli notification bug
- Black box testing untuk Landing & Ticket pages
- Performance optimization untuk socket listeners

**Muhamad Ali Rohman:**
- Add: Rekam medis tab di admin dashboard
- Fix: Skip confirmation double-click issue
- Black box testing untuk Login & Admin dashboard

**Daniel Alfatha:**
- Add: Patient history tab (riwayat kunjungan)
- Add: Semua rekam medis tab dengan filtering
- Fix: Off-shift warning banner
- Refactor: Extract PatientModal component
- Black box testing untuk Doctor dashboard

### Backend Refinement (Zaidan, Justin)

**Zaidan Ali Arroyan:**
- Add: Rekam medis read-only routes untuk admin
- Fix: Role middleware JWT payload issue
- Black box testing untuk access control

**Christopher Justin:**
- Add: TimeHelper utility untuk WIB timezone
- Update: README dengan setup instructions
- Black box testing untuk PDF generation

## Deliverables
- 5 bug fixes
- 5 feature enhancements
- 15 test result documentations
- Complete README & setup guide
- 5 branches merged ke main

## Testing Strategy

### Black Box Testing
- Landing Page & Ticket Page (Ashar)
- Login & Admin Dashboard (Ali)
- Doctor Dashboard & Examination (Daniel)
- Auth & Access Control (Zaidan)
- PDF Generation & Medical Record (Justin)

### Test Coverage
- Happy path scenarios
- Error scenarios
- Edge cases
- Cross-browser compatibility
- Mobile responsiveness

## Definition of Done
- Semua bugs fixed
- 100% feature functionality verified
- Test results documented
- README complete
- Ready untuk production deployment

## Risk & Mitigation
- **Risk**: Testing menemukan critical bugs late → **Mitigation**: Early integration testing
- **Risk**: Performance issues under load → **Mitigation**: Load testing preparation
