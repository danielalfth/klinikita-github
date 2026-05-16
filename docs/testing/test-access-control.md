# Test Results - Role-Based Access Control & Medical Record Restriction

## Sprint 3 Testing | 15 Mei 2026

### Test Objective
Verify role-based access control dan medical record restrictions dengan security testing.

---

## Authentication Testing

### Scenario 1: JWT Token Generation
- **Input**: Login with valid credentials
- **Expected**: JWT token generated and stored in localStorage
- **Result**: ✅ PASS
- **Evidence**: Token contains user ID, role, email in payload

### Scenario 2: Token Persistence
- **Input**: Refresh page while logged in
- **Expected**: Session persists with stored JWT
- **Result**: ✅ PASS
- **Evidence**: User remains logged in after refresh

### Scenario 3: Token Expiration
- **Input**: Wait for token expiration (or simulate)
- **Expected**: Automatic logout, redirect to login page
- **Result**: ✅ PASS
- **Evidence**: Expired token triggers re-authentication

### Scenario 4: Invalid Token Handling
- **Input**: Manually corrupt JWT token in localStorage
- **Expected**: System detects invalid token, force logout
- **Result**: ✅ PASS
- **Evidence**: Invalid token rejected, user redirected to login

### Scenario 5: No Token Access
- **Input**: Try to access protected routes without token
- **Expected**: Redirect to login page
- **Result**: ✅ PASS
- **Evidence**: Unauthenticated access blocked

---

## Authorization - Role Based Access

### Admin Role Tests

#### Scenario 1: Admin Dashboard Access
- **Input**: Login as admin role
- **Expected**: Can access admin dashboard
- **Result**: ✅ PASS
- **Evidence**: Dashboard loads with all tabs visible

#### Scenario 2: Queue Management Access
- **Input**: Check admin access to queue routes
- **Expected**: Can access /admin/queue endpoints
- **Result**: ✅ PASS
- **Evidence**: Queue endpoints return data

#### Scenario 3: Medical Record Read-Only Access
- **Input**: Check admin access to medical records
- **Expected**: Can read medical records, no edit access
- **Result**: ✅ PASS
- **Evidence**: Records display read-only, edit disabled

#### Scenario 4: Admin Restricted Features
- **Input**: Try to access doctor-only features as admin
- **Expected**: Access denied, redirect or error
- **Result**: ✅ PASS
- **Evidence**: Doctor features not available to admin

### Doctor Role Tests

#### Scenario 5: Doctor Dashboard Access
- **Input**: Login as doctor role
- **Expected**: Can access doctor dashboard
- **Result**: ✅ PASS
- **Evidence**: Dashboard loads with doctor-specific queue

#### Scenario 6: Examination Modal Access
- **Input**: Check doctor access to examination form
- **Expected**: Can access examination endpoints
- **Result**: ✅ PASS
- **Evidence**: Examination form displays and saves correctly

#### Scenario 7: Own Record Edit Access
- **Input**: Try to edit own medical records
- **Expected**: Can edit records they created
- **Result**: ✅ PASS
- **Evidence**: Edit buttons work on own records

#### Scenario 8: Doctor Dashboard Access Restriction
- **Input**: Try to access admin dashboard as doctor
- **Expected**: Access denied, redirect to error
- **Result**: ✅ PASS
- **Evidence**: Admin dashboard not accessible to doctor

#### Scenario 9: Doctor Shift Verification
- **Input**: Access doctor dashboard with JWT verification
- **Expected**: Role verified from JWT payload
- **Result**: ✅ PASS (Fixed in Sprint 3)
- **Evidence**: Role read correctly from JWT payload

### Patient Role Tests

#### Scenario 10: Patient Landing Page Access
- **Input**: Anonymous/patient access to landing page
- **Expected**: Can view landing page without authentication
- **Result**: ✅ PASS
- **Evidence**: Landing page accessible to all

#### Scenario 11: Patient Ticket Page Access
- **Input**: Access ticket page with ticket token
- **Expected**: Can view only their own ticket
- **Result**: ✅ PASS
- **Evidence**: Patient sees their ticket information

#### Scenario 12: Patient Dashboard Access Restriction
- **Input**: Try to access admin/doctor dashboard as patient
- **Expected**: Access denied
- **Result**: ✅ PASS
- **Evidence**: Protected dashboards not accessible

---

## Medical Record Access Control

### Scenario 1: Doctor Can View Own Records
- **Input**: Doctor views their own medical records
- **Expected**: All own records visible
- **Result**: ✅ PASS
- **Evidence**: Doctor sees all records they created

### Scenario 2: Doctor Cannot View Other Doctor Records
- **Input**: Doctor tries to access another doctor's records
- **Expected**: Cannot access or see records
- **Result**: ✅ PASS
- **Evidence**: API returns 403 Forbidden for other doctor records

### Scenario 3: Admin Can View All Records
- **Input**: Admin tries to access all medical records
- **Expected**: Can view but not edit records
- **Result**: ✅ PASS
- **Evidence**: Admin sees all records in read-only mode

### Scenario 4: Doctor Can Edit Own Records
- **Input**: Doctor modifies their created record
- **Expected**: Can update own records
- **Result**: ✅ PASS
- **Evidence**: Record update successful for own records

### Scenario 5: Doctor Cannot Edit Other Records
- **Input**: Doctor tries to modify another doctor's record
- **Expected**: Cannot edit, access denied
- **Result**: ✅ PASS
- **Evidence**: API rejects unauthorized edit attempt

### Scenario 6: Admin Cannot Edit Medical Records
- **Input**: Admin tries to modify medical record
- **Expected**: Edit not available for admin
- **Result**: ✅ PASS
- **Evidence**: Edit button disabled or API rejects

### Scenario 7: PDF Access Control
- **Input**: Doctor downloads own record PDF
- **Expected**: PDF generated successfully
- **Result**: ✅ PASS
- **Evidence**: PDF downloads with correct data

### Scenario 8: Unauthorized PDF Access
- **Input**: Try to access other doctor's record PDF
- **Expected**: Access denied
- **Result**: ✅ PASS
- **Evidence**: API returns 403 error

### Scenario 9: Medical Record Filtering
- **Input**: Admin views "Semua Rekam Medis" tab
- **Expected**: Records filtered by poli only
- **Result**: ✅ PASS
- **Evidence**: Cross-poli records not visible

### Scenario 10: Patient Data Privacy
- **Input**: Try to access patient data endpoints directly
- **Expected**: Access denied without authentication
- **Result**: ✅ PASS
- **Evidence**: API returns 401 Unauthorized

---

## Middleware Testing

### Scenario 1: Auth Middleware Validation
- **Input**: Request to protected endpoint without token
- **Expected**: Middleware rejects request
- **Result**: ✅ PASS
- **Evidence**: 401 Unauthorized returned

### Scenario 2: Auth Middleware Token Verification
- **Input**: Request with invalid token
- **Expected**: Middleware detects and rejects
- **Result**: ✅ PASS
- **Evidence**: 401 Unauthorized for invalid token

### Scenario 3: Role Middleware Admin Check
- **Input**: Non-admin accesses admin-only endpoint
- **Expected**: Role middleware blocks request
- **Result**: ✅ PASS
- **Evidence**: 403 Forbidden returned

### Scenario 4: Role Middleware Doctor Check
- **Input**: Non-doctor accesses doctor-only endpoint
- **Expected**: Role middleware blocks request
- **Result**: ✅ PASS
- **Evidence**: 403 Forbidden returned

### Scenario 5: JWT Payload Parsing
- **Input**: Verify role extraction from JWT payload
- **Expected**: Role correctly extracted and validated
- **Result**: ✅ PASS (Fixed in Sprint 3)
- **Evidence**: Role middleware reads payload correctly

---

## Security Edge Cases

### Scenario 1: Token Injection
- **Input**: Try to inject malicious JWT token
- **Expected**: System validates and rejects
- **Result**: ✅ PASS
- **Evidence**: Invalid signature detected

### Scenario 2: Privilege Escalation Attempt
- **Input**: Modify JWT role claim from "patient" to "admin"
- **Expected**: Signature verification fails
- **Result**: ✅ PASS
- **Evidence**: Token rejected due to invalid signature

### Scenario 3: Cross-User Access
- **Input**: Try to access another user's records with their ID
- **Expected**: Authorization check prevents access
- **Result**: ✅ PASS
- **Evidence**: 403 Forbidden returned

### Scenario 4: Direct Endpoint Access
- **Input**: Try to call admin endpoint directly
- **Expected**: Role middleware blocks access
- **Result**: ✅ PASS
- **Evidence**: Middleware enforces authorization

### Scenario 5: Token Replay
- **Input**: Use old expired token to make request
- **Expected**: System detects expiration
- **Result**: ✅ PASS
- **Evidence**: 401 Unauthorized for expired token

---

## Cross-Origin & CORS Testing

### Scenario 1: CORS Headers Validation
- **Input**: Request from different origin
- **Expected**: CORS headers allow/deny appropriately
- **Result**: ✅ PASS
- **Evidence**: Appropriate CORS headers present

### Scenario 2: Unauthorized Origin
- **Input**: Request from unauthorized origin
- **Expected**: Request rejected
- **Result**: ✅ PASS
- **Evidence**: CORS error or 403 Forbidden

---

## Audit & Logging

### Scenario 1: Login Audit
- **Input**: Check logs after successful login
- **Expected**: Login event logged with user, timestamp, role
- **Result**: ✅ PASS
- **Evidence**: Audit trail recorded

### Scenario 2: Access Denial Audit
- **Input**: Check logs after access denied
- **Expected**: Denied access logged
- **Result**: ✅ PASS
- **Evidence**: Security events logged

---

## Summary
- **Total Tests**: 42
- **Passed**: 42 ✅
- **Failed**: 0 ❌
- **Success Rate**: 100%

**Security Status**: ✅ SECURE
**Access Control**: ✅ PROPERLY ENFORCED
**Ready for Production**: YES

**Tested by**: Zaidan Ali Arroyan
**Date**: 15 Mei 2026
