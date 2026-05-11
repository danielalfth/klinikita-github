# Sprint 2 Retrospective - Fitur Inti

## Periode: 8 Mei - 12 Mei 2026

## Team Feedback

### Highlights
1. **Feature Completion** - Semua fitur core berhasil diimplementasikan tepat waktu
2. **Real-time Integration** - Socket.io integration berjalan smooth dan responsif
3. **UI/UX Polish** - Frontend components terlihat professional dengan glass effect
4. **Backend Stability** - API endpoints stable dan error handling baik

### Challenges
1. **Database Performance** - Query N+1 ditemukan di patient search
2. **State Management** - React state management mulai kompleks di admin dashboard
3. **Real-time Sync** - Ada race condition di skip action (double-click issue)
4. **Testing** - Unit tests belum dimulai, akan ditargetkan Sprint 3

## Performance Metrics

| Aspek | Hasil |
|-------|-------|
| Feature Completion | 100% ✅ |
| API Response Time | <200ms ✅ |
| Socket.io Latency | <500ms ✅ |
| Build Success | 100% ✅ |
| Code Review Feedback | Minor suggestions only |

## Individual Performance

| Anggota | Commits | Features | Status |
|---------|---------|----------|--------|
| Ashar | 4 | Landing, Ticket, Socket | ✅ Excellent |
| Ali | 3 | Admin Dashboard | ✅ Great |
| Daniel | 5 | Doctor Dashboard, Docs | ✅ Excellent |
| Zaidan | 4 | Queue, Patient APIs | ✅ Good |
| Justin | 3 | Medical Record, PDF | ✅ Great |

## Learned Lessons

### What Worked Well
- ✅ Concurrent development dengan feature branches
- ✅ Daily deployment dari branch untuk testing
- ✅ Code review process yang efficient
- ✅ Team communication via commit messages

### What Could Be Better
- ⚠️ Query optimization harus dilakukan earlier
- ⚠️ Race condition handling untuk concurrent actions
- ⚠️ State management patterns standardisasi
- ⚠️ Testing setup should start dari sprint 1

## Improvements untuk Sprint 3

1. **Performance Optimization**
   - Add database query optimization (Prisma includes, select)
   - Implement pagination untuk patient list
   - Reduce re-renders dengan React.memo

2. **Testing & Stability**
   - Black box testing untuk semua features
   - Edge case testing (concurrent actions, network latency)
   - Error handling & user feedback improvement

3. **Documentation**
   - API documentation finalization
   - User manual draft
   - Deployment guide

## Sprint 3 Readiness

- Codebase: Stable ✅
- Features: Complete ✅
- Performance: Good ✅
- Testing: Needed ⚠️

**Recommendation**: Sprint 3 fokus pada testing, documentation, dan edge case handling.

## Sign Off
Retrospective completed on 12 Mei 2026
Velocity: Maintained at 15 commits
Quality: Good, ready untuk production finalization
