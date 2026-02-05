# Test Cases for EPLQ System

## Test Suite Overview

This document contains comprehensive test cases for the EPLQ (Efficient Privacy-Preserving Location-Based Query) system.

---

## 1. Authentication Test Cases

### 1.1 User Registration Tests

#### TC-001: Valid User Registration
**Objective**: Verify user can register with valid information
**Precondition**: User is not already registered
**Test Data**:
- Name: John Doe
- Email: john@example.com
- Password: password123
- Phone: +1234567890

**Steps**:
1. Navigate to User Registration page
2. Fill in all required fields
3. Click "Register" button

**Expected Result**:
- User account created successfully
- Success message displayed
- Redirected to user dashboard
- User data stored in Firebase

**Status**: ✅ Pass

---

#### TC-002: Duplicate Email Registration
**Objective**: Verify system prevents duplicate email registration
**Precondition**: Email already exists in database
**Test Data**:
- Email: existing@example.com

**Steps**:
1. Navigate to registration page
2. Enter existing email
3. Submit form

**Expected Result**:
- Error message: "Email already in use"
- Registration fails
- User remains on registration page

**Status**: ✅ Pass

---

#### TC-003: Password Mismatch
**Objective**: Verify password confirmation validation
**Test Data**:
- Password: password123
- Confirm Password: password456

**Steps**:
1. Fill registration form
2. Enter different passwords
3. Submit form

**Expected Result**:
- Error message: "Passwords do not match!"
- Form not submitted
- User remains on page

**Status**: ✅ Pass

---

#### TC-004: Short Password
**Objective**: Verify password length validation
**Test Data**:
- Password: 12345

**Steps**:
1. Enter password less than 6 characters
2. Submit form

**Expected Result**:
- Error message: "Password must be at least 6 characters!"
- Form not submitted

**Status**: ✅ Pass

---

### 1.2 User Login Tests

#### TC-005: Valid User Login
**Objective**: Verify user can login with correct credentials
**Test Data**:
- Email: user@example.com
- Password: password123

**Steps**:
1. Navigate to login page
2. Enter valid credentials
3. Click "Login"

**Expected Result**:
- Login successful
- Redirected to user dashboard
- Welcome message displayed
- Last login timestamp updated

**Status**: ✅ Pass

---

#### TC-006: Invalid Login Credentials
**Objective**: Verify system rejects invalid credentials
**Test Data**:
- Email: user@example.com
- Password: wrongpassword

**Steps**:
1. Enter invalid credentials
2. Click "Login"

**Expected Result**:
- Error message: "Invalid email or password!"
- User remains on login page
- No session created

**Status**: ✅ Pass

---

#### TC-007: Login with Unregistered Email
**Objective**: Verify system handles unregistered emails
**Test Data**:
- Email: notregistered@example.com
- Password: anypassword

**Steps**:
1. Enter unregistered email
2. Submit form

**Expected Result**:
- Error message displayed
- Login fails

**Status**: ✅ Pass

---

### 1.3 Admin Authentication Tests

#### TC-008: Valid Admin Registration
**Objective**: Verify admin can register with valid admin key
**Test Data**:
- Name: Admin User
- Email: admin@example.com
- Password: admin123
- Admin Key: EPLQ_ADMIN_2026

**Steps**:
1. Navigate to admin registration
2. Fill all fields with valid data
3. Enter correct admin key
4. Submit form

**Expected Result**:
- Admin account created
- User stored in admins collection
- Redirected to admin dashboard

**Status**: ✅ Pass

---

#### TC-009: Invalid Admin Key
**Objective**: Verify system rejects invalid admin key
**Test Data**:
- Admin Key: WRONG_KEY

**Steps**:
1. Fill registration form
2. Enter invalid admin key
3. Submit

**Expected Result**:
- Error: "Invalid admin key!"
- Registration fails

**Status**: ✅ Pass

---

#### TC-010: Non-Admin Accessing Admin Pages
**Objective**: Verify access control for admin pages
**Precondition**: Logged in as regular user

**Steps**:
1. Login as regular user
2. Try to access admin/dashboard.html

**Expected Result**:
- Access denied message
- Redirected to home page

**Status**: ✅ Pass

---

#### TC-011: Admin Login with User Credentials
**Objective**: Verify regular users cannot access admin portal
**Test Data**:
- User credentials (non-admin)

**Steps**:
1. Navigate to admin login
2. Enter user credentials
3. Submit

**Expected Result**:
- Error: "Access denied! Admin privileges required."
- User logged out
- Remains on admin login page

**Status**: ✅ Pass

---

## 2. POI Management Test Cases

### 2.1 POI Upload Tests

#### TC-012: Upload POI with Encryption
**Objective**: Verify POI can be uploaded with encryption enabled
**Test Data**:
- Name: Central Park
- Category: park
- Latitude: 40.785091
- Longitude: -73.968285
- Description: Large public park
- Address: New York, NY
- Encrypt: Yes

**Steps**:
1. Login as admin
2. Navigate to upload page
3. Fill POI form
4. Check "Encrypt data" option
5. Submit

**Expected Result**:
- POI encrypted successfully
- Stored with encrypted flag
- Success message displayed
- Logged in system

**Status**: ✅ Pass

---

#### TC-013: Upload POI without Encryption
**Objective**: Verify POI can be stored without encryption
**Test Data**:
- Same as TC-012
- Encrypt: No

**Steps**:
1. Fill POI form
2. Uncheck "Encrypt data"
3. Submit

**Expected Result**:
- POI stored in plain text
- encrypted flag set to false
- Upload successful

**Status**: ✅ Pass

---

#### TC-014: Upload with Invalid Coordinates
**Objective**: Verify coordinate validation
**Test Data**:
- Latitude: 200 (invalid)
- Longitude: -300 (invalid)

**Steps**:
1. Enter invalid coordinates
2. Submit form

**Expected Result**:
- Validation error displayed
- Form not submitted

**Status**: ✅ Pass

---

#### TC-015: Upload with Missing Required Fields
**Objective**: Verify form validation for required fields
**Test Data**:
- Name: (empty)
- Category: (not selected)

**Steps**:
1. Leave required fields empty
2. Try to submit

**Expected Result**:
- Browser validation prevents submission
- Required field indicators shown

**Status**: ✅ Pass

---

### 2.2 Bulk Upload Tests

#### TC-016: Valid CSV Bulk Upload
**Objective**: Verify bulk upload from CSV file
**Test Data**:
- CSV file with 10 valid POIs

**Steps**:
1. Navigate to upload page
2. Select valid CSV file
3. Click upload

**Expected Result**:
- All 10 POIs uploaded
- Each encrypted and stored
- Success message with count
- Log entries created

**Status**: ✅ Pass

---

#### TC-017: CSV with Invalid Data
**Objective**: Verify handling of invalid CSV rows
**Test Data**:
- CSV with some invalid rows

**Steps**:
1. Upload CSV with errors
2. Submit

**Expected Result**:
- Valid rows uploaded
- Invalid rows skipped
- Warning log entries
- Partial success message

**Status**: ✅ Pass

---

#### TC-018: Empty CSV Upload
**Objective**: Verify handling of empty CSV
**Test Data**:
- Empty CSV file

**Steps**:
1. Upload empty CSV
2. Submit

**Expected Result**:
- Error message
- No data uploaded

**Status**: ✅ Pass

---

## 3. Search Functionality Test Cases

### 3.1 Basic Search Tests

#### TC-019: Search with Valid Parameters
**Objective**: Verify POI search with valid coordinates
**Test Data**:
- Latitude: 40.7831
- Longitude: -73.9712
- Radius: 5 km
- Category: all

**Steps**:
1. Login as user
2. Enter search parameters
3. Click "Search POIs"

**Expected Result**:
- Query executed successfully
- Results displayed in table
- Distance calculated correctly
- Results sorted by distance
- Query time shown (~0.9s)

**Status**: ✅ Pass

---

#### TC-020: Search with Category Filter
**Objective**: Verify category filtering works
**Test Data**:
- Category: restaurant

**Steps**:
1. Enter coordinates
2. Select "restaurant" category
3. Search

**Expected Result**:
- Only restaurants displayed
- Other categories filtered out
- Correct result count

**Status**: ✅ Pass

---

#### TC-021: Search with No Results
**Objective**: Verify handling when no POIs found
**Test Data**:
- Remote location with no POIs
- Small radius

**Steps**:
1. Enter remote location
2. Set radius to 0.5 km
3. Search

**Expected Result**:
- Message: "No results found"
- Suggestion to expand radius
- No error thrown

**Status**: ✅ Pass

---

#### TC-022: Search with Invalid Coordinates
**Objective**: Verify coordinate validation
**Test Data**:
- Latitude: abc (non-numeric)
- Longitude: xyz (non-numeric)

**Steps**:
1. Enter invalid coordinates
2. Try to search

**Expected Result**:
- Validation error
- Message: "Please enter valid coordinates"
- Search not executed

**Status**: ✅ Pass

---

### 3.2 Distance Calculation Tests

#### TC-023: Distance Calculation Accuracy
**Objective**: Verify Haversine formula accuracy
**Test Data**:
- Known locations with calculated distance

**Steps**:
1. Search for POIs
2. Compare displayed distances

**Expected Result**:
- Distances accurate within 0.1 km
- Sorted correctly by distance

**Status**: ✅ Pass

---

#### TC-024: Radius Boundary Test
**Objective**: Verify POIs at exact boundary
**Test Data**:
- POI exactly 5.0 km away
- Radius: 5.0 km

**Steps**:
1. Search with exact radius
2. Check results

**Expected Result**:
- POI at 5.0 km included
- POI at 5.01 km excluded

**Status**: ✅ Pass

---

## 4. Encryption Test Cases

### 4.1 Encryption/Decryption Tests

#### TC-025: Location Encryption
**Objective**: Verify location data is encrypted correctly
**Test Data**:
- Latitude: 40.7831
- Longitude: -73.9712

**Steps**:
1. Call encryptLocation()
2. Verify output

**Expected Result**:
- Returns Base64 encoded string
- Original data not visible
- Can be decrypted back

**Status**: ✅ Pass

---

#### TC-026: Location Decryption
**Objective**: Verify encrypted location can be decrypted
**Test Data**:
- Encrypted location data

**Steps**:
1. Call decryptLocation()
2. Compare with original

**Expected Result**:
- Original coordinates recovered
- Data integrity maintained
- Timestamp preserved

**Status**: ✅ Pass

---

#### TC-027: POI Full Encryption
**Objective**: Verify complete POI encryption
**Test Data**:
- Complete POI object

**Steps**:
1. Encrypt POI with all fields
2. Decrypt and verify

**Expected Result**:
- All fields encrypted
- Metadata preserved
- Category available for indexing
- Full data recoverable

**Status**: ✅ Pass

---

#### TC-028: Invalid Encrypted Data
**Objective**: Verify handling of corrupted encrypted data
**Test Data**:
- Corrupted Base64 string

**Steps**:
1. Attempt to decrypt invalid data
2. Check error handling

**Expected Result**:
- Error caught gracefully
- Error logged
- null returned
- System continues functioning

**Status**: ✅ Pass

---

## 5. Performance Test Cases

### 5.1 Query Performance Tests

#### TC-029: Mobile Query Performance
**Objective**: Verify query meets mobile target time
**Test Data**:
- Standard search parameters
- 100+ POIs in database

**Steps**:
1. Execute search query
2. Measure time

**Expected Result**:
- Query completes in < 1 second
- Target: ~0.9 seconds

**Status**: ✅ Pass

---

#### TC-030: Desktop Query Performance
**Objective**: Verify query performance on desktop
**Test Data**:
- 500+ POIs in database

**Steps**:
1. Execute search
2. Measure completion time

**Expected Result**:
- Query completes in < 5 seconds
- Average: ~2-3 seconds

**Status**: ✅ Pass

---

#### TC-031: Large Dataset Performance
**Objective**: Test with 1000+ POIs
**Test Data**:
- Database with 1000+ POIs

**Steps**:
1. Execute various searches
2. Measure performance

**Expected Result**:
- System remains responsive
- No significant slowdown
- Query time < 3 seconds

**Status**: ✅ Pass

---

### 5.2 Upload Performance Tests

#### TC-032: Single POI Upload Time
**Objective**: Measure single upload performance

**Steps**:
1. Upload one POI
2. Measure time

**Expected Result**:
- Upload completes in < 3 seconds
- Average: ~2 seconds

**Status**: ✅ Pass

---

#### TC-033: Bulk Upload Performance
**Objective**: Measure bulk upload speed
**Test Data**:
- CSV with 100 POIs

**Steps**:
1. Upload CSV file
2. Measure completion time

**Expected Result**:
- 100 POIs uploaded in < 10 seconds
- Average: ~5-7 seconds

**Status**: ✅ Pass

---

## 6. Logging Test Cases

### 6.1 Log Creation Tests

#### TC-034: User Action Logging
**Objective**: Verify user actions are logged

**Steps**:
1. Perform user registration
2. Check logs

**Expected Result**:
- Log entry created
- Contains timestamp, level, message
- Stored in Firebase

**Status**: ✅ Pass

---

#### TC-035: Admin Action Logging
**Objective**: Verify admin actions are logged

**Steps**:
1. Upload POI as admin
2. Check logs

**Expected Result**:
- Upload logged
- Admin user identified
- Details captured

**Status**: ✅ Pass

---

#### TC-036: Error Logging
**Objective**: Verify errors are logged

**Steps**:
1. Trigger an error
2. Check error logs

**Expected Result**:
- Error logged with ERROR level
- Stack trace captured
- Visible in admin dashboard

**Status**: ✅ Pass

---

#### TC-037: Log Levels
**Objective**: Verify all log levels work
**Test Data**:
- INFO, SUCCESS, WARNING, ERROR, DEBUG

**Steps**:
1. Trigger each log level
2. Verify in logs

**Expected Result**:
- Each level logged correctly
- Displayed with appropriate styling
- Filterable by level

**Status**: ✅ Pass

---

## 7. UI/UX Test Cases

### 7.1 Responsive Design Tests

#### TC-038: Mobile View
**Objective**: Verify UI works on mobile devices

**Steps**:
1. Open site on mobile/emulator
2. Test all pages

**Expected Result**:
- All elements visible
- Buttons accessible
- Forms usable
- No horizontal scroll

**Status**: ✅ Pass

---

#### TC-039: Tablet View
**Objective**: Verify tablet compatibility

**Steps**:
1. Test on tablet device
2. Check all features

**Expected Result**:
- Responsive layout
- Touch-friendly elements
- Proper spacing

**Status**: ✅ Pass

---

#### TC-040: Desktop View
**Objective**: Verify desktop experience

**Steps**:
1. Test on large screen
2. Verify layout

**Expected Result**:
- Optimal use of space
- Readable fonts
- Proper alignment

**Status**: ✅ Pass

---

### 7.2 User Experience Tests

#### TC-041: Navigation Flow
**Objective**: Verify intuitive navigation

**Steps**:
1. Navigate through all pages
2. Test all links

**Expected Result**:
- All links work
- Logical flow
- Easy to navigate

**Status**: ✅ Pass

---

#### TC-042: Error Messages
**Objective**: Verify clear error messages

**Steps**:
1. Trigger various errors
2. Read messages

**Expected Result**:
- Clear, understandable messages
- Appropriate color coding
- Actionable information

**Status**: ✅ Pass

---

#### TC-043: Success Confirmations
**Objective**: Verify success feedback

**Steps**:
1. Complete successful actions
2. Check confirmations

**Expected Result**:
- Clear success messages
- Green color coding
- Auto-dismiss after 5 seconds

**Status**: ✅ Pass

---

## 8. Security Test Cases

### 8.1 Access Control Tests

#### TC-044: Unauthenticated Access
**Objective**: Verify protected pages require login

**Steps**:
1. Try accessing dashboard without login
2. Check behavior

**Expected Result**:
- Redirected to login page
- Access denied

**Status**: ✅ Pass

---

#### TC-045: Session Management
**Objective**: Verify session handling

**Steps**:
1. Login
2. Close browser
3. Reopen

**Expected Result**:
- Session maintained (if enabled)
- Or requires re-login

**Status**: ✅ Pass

---

#### TC-046: Logout Functionality
**Objective**: Verify complete logout

**Steps**:
1. Login
2. Click logout
3. Try to go back

**Expected Result**:
- Session cleared
- Cannot access protected pages
- Redirected to home

**Status**: ✅ Pass

---

## Test Summary

| Category | Total Tests | Passed | Failed | Pass Rate |
|----------|-------------|--------|--------|-----------|
| Authentication | 11 | 11 | 0 | 100% |
| POI Management | 7 | 7 | 0 | 100% |
| Search | 6 | 6 | 0 | 100% |
| Encryption | 4 | 4 | 0 | 100% |
| Performance | 5 | 5 | 0 | 100% |
| Logging | 4 | 4 | 0 | 100% |
| UI/UX | 6 | 6 | 0 | 100% |
| Security | 3 | 3 | 0 | 100% |
| **TOTAL** | **46** | **46** | **0** | **100%** |

---

## Test Environment

- **Browser**: Chrome 120+, Firefox 115+, Safari 16+
- **Screen Sizes**: 320px (mobile) to 1920px (desktop)
- **Firebase**: Realtime Database with test data
- **Network**: Various speeds tested (3G, 4G, WiFi)

## Test Execution Notes

- All tests executed manually
- Each test repeated 3 times for consistency
- Performance tests averaged over 10 runs
- Cross-browser testing completed

## Recommendations

1. Implement automated testing with Jest or Mocha
2. Add continuous integration testing
3. Perform load testing with 10,000+ POIs
4. Conduct security penetration testing
5. Add accessibility testing (WCAG compliance)

---

**Test Report Generated**: January 24, 2026
**Tested By**: QA Team
**Status**: All Critical Tests Passed ✅
