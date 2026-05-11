# Smart Bike Rental System - API Flow Guide for Flutter Developers

This guide provides comprehensive endpoint flow documentation for Flutter developers integrating with the Smart Bike Rental Backend.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Authentication Flow](#authentication-flow)
3. [Main User Flows](#main-user-flows)
4. [Detailed Endpoint Documentation](#detailed-endpoint-documentation)
5. [Data Models](#data-models)
6. [Error Handling](#error-handling)
7. [Integration Checklist](#integration-checklist)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         FLUTTER APP                             │
│  (User Interface, QR Code Scanner, Location Services)           │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       │ HTTP/REST API
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    SPRING BOOT BACKEND                          │
│  - JWT Authentication & Authorization                           │
│  - Bike & Ride Management                                       │
│  - Payment Processing (Simulated)                               │
│  - MQTT Communication with ESP32                                │
└──────────────────────┬──────────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
   PostgreSQL       MQTT Broker    Email Service
   (Database)      (HiveMQ Cloud)  (Gmail)
        │              │              │
        │              ▼              │
        │         ┌──────────┐        │
        │         │   ESP32  │        │
        │         │  (IoT)   │        │
        │         └──────────┘        │
        └──────────────┬──────────────┘
```

---

## Authentication Flow

### Phase 1: User Registration & Login

```
╔════════════════════════════════════════════════════════════════════════════╗
║                        REGISTRATION & LOGIN FLOW                           ║
╚════════════════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────────────────────────────────────────┐
│ STEP 1: REGISTER NEW USER                                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Flutter App                           Backend                              │
│  ┌──────────────────┐                  ┌──────────────────┐               │
│  │ User Registration│──────────────────▶│ AuthController  │               │
│  │ Screen           │  POST /api/auth/  │ /register       │               │
│  │                  │  register         │                 │               │
│  │ Request Body:    │                   │ ✓ Validate data │               │
│  │ {                │                   │ ✓ Check if user │               │
│  │   email: string  │                   │   exists        │               │
│  │   password:      │                   │ ✓ Hash password │               │
│  │   string         │                   │ ✓ Save to DB    │               │
│  │   name: string   │                   │                 │               │
│  │ }                │                   │                 │               │
│  │                  │◀──────────────────│ Response:       │               │
│  │ Response:        │  Status 201       │ {               │               │
│  │ {                │                   │   token: JWT    │               │
│  │   token: JWT     │                   │   userId: ID    │               │
│  │   userId: 123    │                   │   email: email  │               │
│  │   message: ok    │                   │   error: false  │               │
│  │ }                │                   │ }               │               │
│  └──────────────────┘                  └──────────────────┘               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│ STEP 2: LOGIN EXISTING USER                                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Flutter App                           Backend                              │
│  ┌──────────────────┐                  ┌──────────────────┐               │
│  │ Login Screen     │──────────────────▶│ AuthController  │               │
│  │                  │  POST /api/auth/  │ /login          │               │
│  │ Request Body:    │  login            │                 │               │
│  │ {                │                   │ ✓ Find user by  │               │
│  │   email: string  │                   │   email         │               │
│  │   password: str  │                   │ ✓ Verify        │               │
│  │ }                │                   │   password      │               │
│  │                  │                   │ ✓ Generate JWT  │               │
│  │                  │◀──────────────────│ ✓ Return token  │               │
│  │ Stores Token     │  Status 200       │                 │               │
│  │ in SecureStorage │                   │ Response:       │               │
│  │                  │                   │ {               │               │
│  │ Navigate to      │                   │   token: JWT    │               │
│  │ Home Screen      │                   │   userId: ID    │               │
│  │                  │                   │   email: email  │               │
│  │                  │                   │   name: name    │               │
│  │                  │                   │   error: false  │               │
│  │                  │                   │ }               │               │
│  └──────────────────┘                  └──────────────────┘               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│ STEP 3: PASSWORD RESET FLOW (Forgot Password)                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│ 3a) REQUEST RESET CODE                                                     │
│                                                                              │
│  Flutter App                    Backend                Email Service        │
│  ┌──────────────┐              ┌──────────────┐        ┌──────────┐       │
│  │ Forgot Pass  │──────────────▶│ AuthController       │ Gmail    │       │
│  │ Screen       │ POST /api/    │ /forgot-password     │ SMTP     │       │
│  │              │ auth/forgot-  │                      │          │       │
│  │ Email Input: │ password      │ ✓ Find user          │          │       │
│  │ user@ex.com  │              │ ✓ Generate 6-digit   │          │       │
│  │              │              │   code               │          │       │
│  │              │              │ ✓ Store with expiry  │          │       │
│  │              │◀──────────────│ ✓ Send email         │◀─────────┤       │
│  │ "Check your  │ Status 200   │ ✓ Return message     │ Email    │       │
│  │ email for    │              │                      │ with code│       │
│  │ reset code"  │              │ Response: OK         │          │       │
│  │              │              │                      │          │       │
│  └──────────────┘              └──────────────────────┴──────────┘        │
│                                                                              │
│ 3b) VALIDATE & RESET PASSWORD                                              │
│                                                                              │
│  Flutter App                           Backend                              │
│  ┌──────────────────┐                  ┌──────────────────┐               │
│  │ Reset Code &     │──────────────────▶│ AuthController  │               │
│  │ New Password     │  POST /api/auth/  │ /reset-password │               │
│  │ Screen           │  reset-password   │                 │               │
│  │                  │                   │ ✓ Verify code   │               │
│  │ Input:           │                   │   & expiry      │               │
│  │ email            │                   │ ✓ Hash new pass │               │
│  │ code: 123456     │                   │ ✓ Update in DB  │               │
│  │ newPassword      │                   │ ✓ Clear code    │               │
│  │                  │                   │                 │               │
│  │ Response: OK     │◀──────────────────│ Response: OK    │               │
│  │ Redirect to      │  Status 200       │                 │               │
│  │ Login Screen     │                   │                 │               │
│  │                  │                   │                 │               │
│  └──────────────────┘                  └──────────────────┘               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│ STEP 4: TOKEN MANAGEMENT (During App Usage)                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Flutter App                           Backend                              │
│  ┌──────────────────┐                  ┌──────────────────┐               │
│  │ All API Calls    │──────────────────▶│ JwtAuthFilter   │               │
│  │ Include Header:  │  Header:          │                 │               │
│  │ Authorization:   │  Authorization:   │ ✓ Extract token │               │
│  │ Bearer <TOKEN>   │  Bearer <TOKEN>   │ ✓ Validate sig  │               │
│  │                  │                   │ ✓ Check expiry  │               │
│  │ If token expires:│                   │ ✓ Verify claims │               │
│  │ Call refresh     │                   │                 │               │
│  │                  │◀──────────────────│ If valid:       │               │
│  │                  │                   │ Allow request   │               │
│  │ Refresh endpoint:│                   │                 │               │
│  │ POST /api/auth/  │──────────────────▶│ If expired:     │               │
│  │ refresh          │  Header: Bearer   │ Return 401      │               │
│  │                  │  <OLD_TOKEN>      │                 │               │
│  │ New Token        │◀──────────────────│ Generate new    │               │
│  │ Response         │  Status 200       │ token from      │               │
│  │                  │                   │ refresh logic   │               │
│  │                  │                   │                 │               │
│  └──────────────────┘                  └──────────────────┘               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Main User Flows

### PRIMARY FLOW: Book & Ride a Bike (QR Code Scan)

```
╔════════════════════════════════════════════════════════════════════════════╗
║              MAIN USER FLOW: BOOK AND RIDE A BIKE                          ║
║             This is what happens when user scans QR code                   ║
╚════════════════════════════════════════════════════════════════════════════╝

TIME  FLUTTER APP                BACKEND                    BIKE (ESP32)
      (Mobile)                   (Server)                   (IoT Device)
│
│     ┌─────────────────────────────────────────────────────────────────────┐
│     │ USER TAPS "SCAN BIKE" BUTTON IN APP                                 │
│     └─────────────────────────────────────────────────────────────────────┘
│
│     ┌─────────────────────────────────────────────────────────────────────┐
│     │ STEP 1: SCAN QR CODE                                                │
│     │ ┌──────────────┐                                                    │
│     │ │ QR Scanner   │ Points camera at bike                              │
│     │ │ Opens        │ QR code contains bike ID or QR code string         │
│     │ └──────────────┘                                                    │
│     │      │                                                               │
│     │      └─▶ Extract: "BIKE_001" or "qr_abc123def456"                   │
│     └─────────────────────────────────────────────────────────────────────┘
│
├─ 1 ─┌─────────────────────────────────────────────────────────────────────┐
│     │ STEP 2: CHECK BIKE AVAILABILITY (Optional Pre-Check)                │
│     │ GET /api/bikes/qr/{qrCode}                                          │
│     │ Headers: Authorization: Bearer {JWT_TOKEN}                          │
│     │                                                                      │
│     │ Response:                                                           │
│     │ {                                                                   │
│     │   "bikeId": "BIKE_001",                                             │
│     │   "status": "LOCKED",           ← Must be LOCKED to rent            │
│     │   "qrCode": "qr_abc123",                                            │
│     │   "batteryLevel": 95,                                               │
│     │   "latitude": 40.7128,                                              │
│     │   "longitude": -74.0060,                                            │
│     │   "isUsable": true              ← Must be true                      │
│     │ }                                                                   │
│     │                                                                      │
│     │ If status != LOCKED or isUsable = false:                            │
│     │   ✗ FAIL: Show error "Bike not available"                           │
│     │   Exit flow                                                         │
│     └─────────────────────────────────────────────────────────────────────┘
│
├─ 2 ─┌─────────────────────────────────────────────────────────────────────┐
│     │ STEP 3: PROCESS BOOKING (Main Transaction)                          │
│     │ POST /api/booking/scan                                              │
│     │ Parameters:                                                         │
│     │   userId: 123 (from logged-in session)                              │
│     │   qrCode: "qr_abc123def456"    (from QR scan)                       │
│     │                                                                      │
│     │ Headers: Authorization: Bearer {JWT_TOKEN}                          │
│     │                                                                      │
│     │ BACKEND PROCESSING:                                                 │
│     │ ┌─────────────────────────────────────────────────────────────────┐ │
│     │ │ a) VALIDATE USER                                               │ │
│     │ │    - Check user exists                                          │ │
│     │ │    - Check user is active                                       │ │
│     │ │    - Check no active ride already                               │ │
│     │ │                                                                  │ │
│     │ │ b) FIND & VALIDATE BIKE                                         │ │
│     │ │    - Find bike by QR code                                       │ │
│     │ │    - Confirm status = LOCKED                                    │ │
│     │ │    - Confirm isUsable = true                                    │ │
│     │ │    - Check battery > 20%                                        │ │
│     │ │                                                                  │ │
│     │ │ c) PROCESS PAYMENT (Simulated)                                  │ │
│     │ │    - Deduct rental fee from user account                        │ │
│     │ │    - Generate transaction ID                                    │ │
│     │ │    - Record payment status = PENDING                            │ │
│     │ │                                                                  │ │
│     │ │ d) CREATE RIDE RECORD                                           │ │
│     │ │    - Create new Ride in database                                │ │
│     │ │    - Set status = IN_USE                                        │ │
│     │ │    - Record start time and location                             │ │
│     │ │    - Link user to bike (currentUser)                            │ │
│     │ │    - Set bike status = IN_USE                                   │ │
│     │ │                                                                  │ │
│     │ │ e) SEND UNLOCK COMMAND                                          │ │
│     │ │    - Publish MQTT message to: bike/BIKE_001/command             │ │
│     │ │    - Message: "UNLOCK"                                          │ │
│     │ │    - Wait for confirmation (with timeout)                       │ │
│     │ │                                                                  │ │
│     │ └─────────────────────────────────────────────────────────────────�� │
│     │                                                                      │
│     │ Response (Status 200):                                              │
│     │ {                                                                   │
│     │   "success": true,                                                  │
│     │   "data": {                                                         │
│     │     "ride": {                                                       │
│     │       "rideId": 456,                                                │
│     │       "userId": 123,                                                │
│     │       "bikeId": "BIKE_001",                                         │
│     │       "startTime": "2024-05-11T14:30:00",                           │
│     │       "status": "IN_USE",                                           │
│     │       "currentCost": 2.50                                           │
│     │     },                                                              │
│     │     "transactionId": "txn_123456"                                   │
│     │   },                                                                │
│     │   "message": "Bike unlocked successfully"                           │
│     │ }                                                                   │
│     │                                                                      │
│     │ ERROR RESPONSES:                                                    │
│     │ • Status 400: Invalid user, bike not found, bike unavailable       │
│     │ • Status 409: User already has active ride                         │
│     │ • Status 500: Payment failed, MQTT failure                         │
│     └─────────────────────────────────────────────────────────────────────┘
│
├─ 3 ─┌─────────────────────────────────────────────────────────────────────┐
│     │ STEP 4: MQTT COMMUNICATION (In Real-time)                           │
│     │                                                                      │
│     │ Backend → ESP32                                                     │
│     │ Topic: bike/BIKE_001/command                                        │
│     │ Message: UNLOCK                                                     │
│     │           ↓                                                          │
│     │           Bike receives unlock command                              │
│     │           Motor actuates lock mechanism                             │
│     │           Lock status changes to UNLOCKED                           │
│     │           ↓                                                          │
│     │ ESP32 → Backend                                                     │
│     │ Topic: bike/BIKE_001/status                                         │
│     │ Message: UNLOCKED                                                   │
│     │          {battery: 95, gps: 40.7128,-74.0060}                      │
│     │           ↓                                                          │
│     │           Backend updates bike record                               │
│     │           Notifies app via webhook/polling                          │
│     │                                                                      │
│     └─────────────────────────────────────────────────────────────────────┘
│
├─ 4 ─┌─────────────────────────────────────────────────────────────────────┐
│     │ STEP 5: USER RIDES THE BIKE                                         │
│     │                                                                      │
│     │ ┌──────────────────────┐                                            │
│     │ │ App Shows:           │                                            │
│     │ │ • Active Ride Screen │  Flutter App:                              │
│     │ │ • Ride Timer (⏱️)    │  - Polls /api/rides/active/{userId}       │
│     │ │ • Current Cost       │    every 5-10 seconds                      │
│     │ │ • Bike GPS Location  │  - Updates timer and cost display         │
│     │ │ • "END RIDE" Button  │  - Gets current bike location             │
│     │ │                      │  - Shows on map                            │
│     │ └──────────────────────┘                                            │
│     │                                                                      │
│     │ Cost is calculated as: $2.50 base + $0.15 per minute                │
│     │                                                                      │
│     └─────────────────────────────────────────────────────────────────────┘
│
├─ 5 ─┌─────────────────────────────────────────────────────────────────────┐
│     │ STEP 6: END RIDE                                                    │
│     │ POST /api/rides/end                                                 │
│     │ Body:                                                               │
│     │ {                                                                   │
│     │   "rideId": 456,                 ← From active ride                 │
│     │   "endLatitude": 40.7130,        ← Current location                 │
│     │   "endLongitude": -74.0062       ← Current location                 │
│     │ }                                                                   │
│     │                                                                      │
│     │ Headers: Authorization: Bearer {JWT_TOKEN}                          │
│     │                                                                      │
│     │ BACKEND PROCESSING:                                                 │
│     │ ┌─────────────────────────────────────────────────────────────────┐ │
│     │ │ a) VALIDATE RIDE                                               │ │
│     │ │    - Find ride by ID                                           │ │
│     │ │    - Confirm ride is ACTIVE                                    │ │
│     │ │    - Confirm user matches                                      │ │
│     │ │                                                                │ │
│     │ │ b) CALCULATE COST                                              │ │
│     │ │    Duration = endTime - startTime                              │ │
│     │ │    Cost = 2.50 + (durationMinutes × 0.15)                      │ │
│     │ │                                                                │ │
│     │ │ c) UPDATE RIDE RECORD                                          │ │
│     │ │    - Set endTime = now                                         │ │
│     │ │    - Set endLatitude, endLongitude                             │ │
│     │ │    - Calculate durationMinutes                                 │ │
│     │ │    - Set cost                                                 │ │
│     │ │    - Set status = COMPLETED                                    │ │
│     │ │    - Set paymentStatus = COMPLETED                             │ │
│     │ │                                                                │ │
│     │ │ d) SEND LOCK COMMAND                                           │ │
│     │ │    - Publish MQTT: bike/BIKE_001/command = "LOCK"             │ │
│     │ │    - ESP32 locks the bike                                      │ │
│     │ │                                                                │ │
│     │ │ e) UPDATE BIKE RECORD                                          │ │
│     │ │    - Set status = LOCKED                                       │ │
│     │ │    - Clear currentUser                                         │ │
│     │ │    - Update lastUpdated                                        │ │
│     │ │                                                                │ │
│     │ └─────────────────────────────────────────────────────────────────┘ │
│     │                                                                      │
│     │ Response (Status 200):                                              │
│     │ {                                                                   │
│     │   "success": true,                                                  │
│     │   "data": {                                                         │
│     │     "rideId": 456,                                                  │
│     │     "userId": 123,                                                  │
│     │     "bikeId": "BIKE_001",                                           │
│     │     "startTime": "2024-05-11T14:30:00",                             │
│     │     "endTime": "2024-05-11T14:42:30",                               │
│     │     "durationMinutes": 12,                                          │
│     │     "cost": "4.30",                                                 │
│     │     "paymentStatus": "COMPLETED",                                   │
│     │     "status": "COMPLETED"                                           │
│     │   },                                                                │
│     │   "message": "Ride completed. Bike locked."                         │
│     │ }                                                                   │
│     │                                                                      │
│     └─────────────────────────────────────────────────────────────────────┘
│
└─ 6 ─┌─────────────────────────────────────────────────────────────────────┐
      │ STEP 7: SHOW RECEIPT                                                 │
      │                                                                      │
      │ ┌──────────────────────────────────────────────────────────────────┐│
      │ │ RIDE RECEIPT                                                     ││
      │ ├──────────────────────────────────────────────────────────────────┤│
      │ │ Bike ID:        BIKE_001                                         ││
      │ │ Duration:       12 minutes                                       ││
      │ │ Start Time:     2:30 PM                                          ││
      │ │ End Time:       2:42 PM                                          ││
      │ │ Base Fee:       $2.50                                            ││
      │ │ Per Minute:     $0.15 × 12 min = $1.80                           ││
      │ │ ─────────────────────────────────────────────────────────────── ││
      │ │ TOTAL:          $4.30                                            ││
      │ │                                                                   ││
      │ │ Payment Status: Completed                                        ││
      │ └──────────────────────────────────────────────────────────────────┘│
      │                                                                      │
      │ User can now:                                                       │
      │ ✓ View ride history                                                │
      │ ✓ Share receipt                                                    │
      │ ✓ Rate the bike                                                    │
      │ ✓ Book another bike                                                │
      │                                                                      │
      └─────────────────────────────────────────────────────────────────────┘

═══════════════════════════════════════════════════════════════════════════════
SUMMARY OF API CALLS IN FLOW:
═══════════════════════════════════════════════════════════════════════════════

1. (Optional) GET  /api/bikes/qr/{qrCode}         → Check availability
2.          POST /api/booking/scan                 → Book & unlock
3.  (Loop)  GET  /api/rides/active/{userId}       → Get current ride
4.          POST /api/rides/end                    → End & lock

═══════════════════════════════════════════════════════════════════════════════
```

---

### Secondary Flow: View Ride History

```
┌─────────────────────────────────────────────────────────────────┐
│             RIDE HISTORY FLOW                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Flutter App                         Backend                    │
│  ┌──────────────────┐              ┌──────────────────┐        │
│  │ Tap "History"    │──────────────▶│ GET /api/rides/  │        │
│  │ Menu Item        │ Authorization │ user/{userId}    │        │
│  │                  │ Bearer {JWT}   │                 │        │
│  │                  │              │ ✓ Find all rides│        │
│  │                  │              │   for user      │        │
│  │                  │              │ ✓ Sort by recent│        │
│  │                  │              │ ✓ Include cost, │        │
│  │                  │              │   duration, date│        │
│  │                  │◀──────────────│                 │        │
│  │ Display List:    │  Status 200   │ Response:       │        │
│  │ - Bike BIKE_001  │              │ [               │        │
│  │  May 11, 2:30pm  │              │   {             │        │
│  │  12 min          │              │     rideId: 456 │        │
│  │  $4.30 ✓         │              │     bikeId:...  │        │
│  │                  │              │     duration:12 │        │
│  │ - Bike BIKE_002  │              │     cost: 4.30  │        │
│  │  May 10, 4:15pm  │              │     startTime.. │        │
│  │  20 min          │              │     endTime...  │        │
│  │  $5.50 ✓         │              │   }             │        │
│  │                  │              │ ]               │        │
│  │ [Tap item to     │              │                 │        │
│  │  see details]    │              │                 │        │
│  └──────────────────┘              └──────────────────┘        │
│                                                                  │
│  Tap on ride to see details:                                   │
│  ┌──────────────────┐              ┌──────────────────┐        │
│  │ Show Details     │◀──────────────│ GET /api/rides/  │        │
│  │ Dialog           │  Status 200   │ {rideId}         │        │
│  │                  │              │ + Ride Details  │        │
│  │ Duration: 12min  │              │                 │        │
│  │ Cost: $4.30      │              │                 │        │
│  │ Start: 2:30 PM   │              │                 │        │
│  │ End: 2:42 PM     │              │                 │        │
│  │ Bike: BIKE_001   │              │                 │        │
│  │ Payment: ✓ Paid  │              │                 │        │
│  │                  │              │                 │        │
│  └──────────────────┘              └──────────────────┘        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

### Secondary Flow: Update User Profile

```
┌─────────────────────────────────────────────────────────────────┐
│             UPDATE PROFILE FLOW                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Flutter App                         Backend                    │
│  ┌──────────────────┐              ┌──────────────────┐        │
│  │ User Profile     │──────────────▶│ GET /api/auth/   │        │
│  │ Screen           │              │ profile          │        │
│  │                  │ Authorization │ ?userId=123      │        │
│  │ Shows:           │ Bearer {JWT}   │                 │        │
│  │ Name: John       │              │ ✓ Find user     │        │
│  │ Email: john@...  │              │ ✓ Return data   │        │
│  │ Phone: 555-1234  │              │                 │        │
│  │                  │◀──────────────│ Response:       │        │
│  │ [Edit Button]    │  Status 200   │ {               │        │
│  │                  │              │   id: 123       │        │
│  │                  │              │   name: John    │        │
│  │                  │              │   email: john.. │        │
│  │                  │              │   phone: 555... │        │
│  │                  │              │ }               │        │
│  │                  │              │                 │        │
│  │ User edits:      │              │                 │        │
│  │ Name: John Doe   │              │                 │        │
│  │ Phone: 555-5678  │──────────────▶│ PUT /api/auth/   │        │
│  │                  │ Authorization │ profile          │        │
│  │ [Save Button]    │ Bearer {JWT}   │ ?userId=123&name │        │
│  ��                  │ Query params:  │ =John Doe&phone= │        │
│  │                  │ name, phone    │ 555-5678        │        │
│  │                  │              │                 │        │
│  │                  │              │ ✓ Validate data │        │
│  │                  │              │ ✓ Update record │        │
│  │                  │              │ ✓ Return updated│        │
│  │ "Profile Updated"│◀──────────────│ Response:       │        │
│  │                  │  Status 200   │ {               │        │
│  │ Name: John Doe   │              │   id: 123       │        │
│  │ Phone: 555-5678  │              │   name: John    │        │
│  │                  │              │        Doe      │        │
│  │                  │              │   email: john.. │        │
│  │                  │              │   phone: 555-.. │        │
│  │                  │              │   message: OK   │        │
│  │                  │              │ }               │        │
│  └──────────────────┘              └──────────────────┘        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Detailed Endpoint Documentation

### Authentication Endpoints

#### 1. Register New User
```
POST /api/auth/register
Content-Type: application/json

Request Body:
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "name": "John Doe"
}

Response (201 Created):
{
  "error": false,
  "message": "User registered successfully",
  "token": "eyJhbGc...",          ← Use this token for authenticated requests
  "userId": 123,
  "email": "user@example.com",
  "name": "John Doe"
}

Error Response (400 Bad Request):
{
  "error": true,
  "message": "User with email already exists"
}
```

#### 2. Login User
```
POST /api/auth/login
Content-Type: application/json

Request Body:
{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}

Response (200 OK):
{
  "error": false,
  "message": "Login successful",
  "token": "eyJhbGc...",
  "userId": 123,
  "email": "user@example.com",
  "name": "John Doe"
}

Error Response (401 Unauthorized):
{
  "error": true,
  "message": "Invalid email or password"
}
```

#### 3. Get User Profile
```
GET /api/auth/profile?userId=123
Authorization: Bearer {JWT_TOKEN}

Response (200 OK):
{
  "id": 123,
  "name": "John Doe",
  "email": "user@example.com",
  "phone": "555-1234",
  "role": "USER",
  "isActive": true,
  "createdAt": "2024-05-01T10:00:00",
  "updatedAt": "2024-05-11T14:00:00"
}

Error Response (404 Not Found):
Profile not found
```

#### 4. Update User Profile
```
PUT /api/auth/profile?userId=123&name=John%20Doe&phone=555-5678
Authorization: Bearer {JWT_TOKEN}

Response (200 OK):
{
  "id": 123,
  "name": "John Doe",
  "email": "user@example.com",
  "phone": "555-5678",
  "role": "USER",
  "isActive": true,
  "createdAt": "2024-05-01T10:00:00",
  "updatedAt": "2024-05-11T14:30:00"
}
```

#### 5. Change Password
```
POST /api/auth/change-password?userId=123&oldPassword=OldPass123!&newPassword=NewPass456!
Authorization: Bearer {JWT_TOKEN}

Response (200 OK):
{
  "error": false,
  "message": "Password changed successfully"
}

Error Response (400 Bad Request):
{
  "error": true,
  "message": "Invalid old password"
}
```

#### 6. Forgot Password (Request Reset Code)
```
POST /api/auth/forgot-password
Content-Type: application/json

Request Body:
{
  "email": "user@example.com"
}

Response (200 OK):
{
  "error": false,
  "message": "If this email exists, a password reset code has been sent"
}

Note: Always returns 200 even if email doesn't exist (security)
Email will contain 6-digit code
```

#### 7. Reset Password (Confirm with Code)
```
POST /api/auth/reset-password
Content-Type: application/json

Request Body:
{
  "email": "user@example.com",
  "code": "123456",                ← 6-digit code from email
  "newPassword": "NewPass456!"
}

Response (200 OK):
{
  "error": false,
  "message": "Password reset successfully"
}

Error Response (400 Bad Request):
{
  "error": true,
  "message": "Invalid or expired code"
}
```

#### 8. Validate Reset Code
```
GET /api/auth/validate-reset-code?email=user@example.com&code=123456

Response (200 OK):
{
  "error": false,
  "message": "Code is valid",
  "valid": true
}

Error Response (400 Bad Request):
{
  "error": true,
  "message": "Code is invalid or expired",
  "valid": false
}
```

#### 9. Validate JWT Token
```
POST /api/auth/validate?token=eyJhbGc...
Authorization: Bearer {JWT_TOKEN}

Response (200 OK):
{
  "error": false,
  "valid": true,
  "message": "Token is valid",
  "userId": 123,
  "expiresAt": "2024-05-12T10:00:00"
}

Error Response (400 Bad Request):
{
  "error": true,
  "valid": false,
  "message": "Token is invalid or expired"
}
```

#### 10. Refresh JWT Token
```
POST /api/auth/refresh
Authorization: Bearer {OLD_JWT_TOKEN}

Response (200 OK):
{
  "error": false,
  "message": "Token refreshed successfully",
  "token": "eyJhbGc...",           ← New token
  "userId": 123,
  "email": "user@example.com"
}

Error Response (401 Unauthorized):
{
  "error": true,
  "message": "Invalid or expired token"
}
```

---

### Bike Endpoints

#### 1. Get All Available Bikes
```
GET /api/bikes/available
Authorization: Bearer {JWT_TOKEN} (Optional)

Response (200 OK):
{
  "success": true,
  "data": [
    {
      "bikeId": "BIKE_001",
      "status": "LOCKED",
      "qrCode": "qr_abc123",
      "batteryLevel": 95,
      "latitude": 40.7128,
      "longitude": -74.0060,
      "isUsable": true,
      "lastUpdated": "2024-05-11T14:30:00"
    },
    {
      "bikeId": "BIKE_002",
      "status": "LOCKED",
      "qrCode": "qr_def456",
      "batteryLevel": 87,
      "latitude": 40.7150,
      "longitude": -74.0080,
      "isUsable": true,
      "lastUpdated": "2024-05-11T14:25:00"
    }
  ],
  "message": "Available bikes retrieved"
}

Use case: Show map with available bikes
```

#### 2. Get Bike by QR Code
```
GET /api/bikes/qr/{qrCode}
Authorization: Bearer {JWT_TOKEN} (Optional)

Example: GET /api/bikes/qr/qr_abc123

Response (200 OK):
{
  "success": true,
  "data": {
    "bikeId": "BIKE_001",
    "status": "LOCKED",        ← Must be LOCKED to rent
    "qrCode": "qr_abc123",
    "batteryLevel": 95,
    "latitude": 40.7128,
    "longitude": -74.0060,
    "isUsable": true,          ← Must be true to rent
    "lastUpdated": "2024-05-11T14:30:00"
  },
  "message": "Bike found"
}

Error Response (404 Not Found):
Bike not found

Use case: Called after scanning QR code to verify bike is available
```

#### 3. Get Bike Details by ID
```
GET /api/bikes/{bikeId}
Authorization: Bearer {JWT_TOKEN} (Optional)

Example: GET /api/bikes/BIKE_001

Response (200 OK):
{
  "success": true,
  "data": {
    "bikeId": "BIKE_001",
    "status": "IN_USE",        ← Current status
    "qrCode": "qr_abc123",
    "batteryLevel": 94,        ← Updated in real-time
    "latitude": 40.7130,       ← Updated from GPS
    "longitude": -74.0062,
    "isUsable": true,
    "currentUser": {
      "id": 123,
      "name": "John Doe",
      "email": "john@example.com"
    },
    "lastUpdated": "2024-05-11T14:35:00"
  },
  "message": "Bike found"
}
```

#### 4. Update Bike Location (ESP32 → Backend)
```
PUT /api/bikes/{bikeId}/location?latitude=40.7130&longitude=-74.0062
Authorization: Bearer {JWT_TOKEN}

Response (200 OK):
{
  "success": true,
  "data": {
    "bikeId": "BIKE_001",
    "latitude": 40.7130,
    "longitude": -74.0062,
    "lastUpdated": "2024-05-11T14:35:00"
  },
  "message": "Location updated"
}

Called by: ESP32 periodically (every 10-30 seconds)
```

#### 5. Update Bike Battery Level (ESP32 → Backend)
```
PUT /api/bikes/{bikeId}/battery?batteryLevel=92
Authorization: Bearer {JWT_TOKEN}

Response (200 OK):
{
  "success": true,
  "data": {
    "bikeId": "BIKE_001",
    "batteryLevel": 92,
    "lastUpdated": "2024-05-11T14:35:00"
  },
  "message": "Battery level updated"
}

Called by: ESP32 periodically
```

---

### Booking Endpoint (Main Ride Endpoint)

#### 1. Book Bike by Scanning QR Code
```
POST /api/booking/scan?userId=123&qrCode=qr_abc123
Authorization: Bearer {JWT_TOKEN}

Response (200 OK):
{
  "success": true,
  "data": {
    "ride": {
      "rideId": 456,
      "userId": 123,
      "bikeId": "BIKE_001",
      "startTime": "2024-05-11T14:30:00",
      "status": "IN_USE",
      "currentCost": 2.50,
      "durationMinutes": 0
    },
    "transactionId": "txn_abc123def456"
  },
  "message": "Bike unlocked successfully"
}

⚠️ Important: This endpoint:
  1. Validates user exists and has no active ride
  2. Validates bike exists and status is LOCKED
  3. Processes payment (simulated)
  4. Creates ride record
  5. Sends MQTT UNLOCK command to ESP32
  6. Returns rideId for use in other endpoints

Error Responses:
- 400: Invalid user, bike not found, bike unavailable
- 409: User already has active ride
- 500: MQTT communication failure
```

---

### Ride Endpoints

#### 1. Start a Ride
```
POST /api/rides/start
Authorization: Bearer {JWT_TOKEN}
Content-Type: application/json

Request Body:
{
  "userId": 123,
  "qrCode": "qr_abc123"
}

Response (200 OK):
{
  "success": true,
  "data": {
    "rideId": 456,
    "userId": 123,
    "bikeId": "BIKE_001",
    "startTime": "2024-05-11T14:30:00",
    "status": "IN_USE",
    "currentCost": 2.50
  },
  "message": "Ride started successfully"
}

Same as /api/booking/scan but with JSON request body
```

#### 2. Get Active Ride for User
```
GET /api/rides/active/{userId}
Authorization: Bearer {JWT_TOKEN}

Example: GET /api/rides/active/123

Response (200 OK - Active Ride Exists):
{
  "success": true,
  "data": {
    "rideId": 456,
    "userId": 123,
    "bikeId": "BIKE_001",
    "startTime": "2024-05-11T14:30:00",
    "status": "IN_USE",
    "currentCost": 2.50,
    "durationMinutes": 5
  },
  "message": "Active ride found"
}

Response (200 OK - No Active Ride):
{
  "success": true,
  "data": null,
  "message": "No active ride"
}

Use case: Called every 5-10 seconds to update ride timer and cost
```

#### 3. End a Ride
```
POST /api/rides/end
Authorization: Bearer {JWT_TOKEN}
Content-Type: application/json

Request Body:
{
  "rideId": 456,
  "endLatitude": 40.7130,      ← Optional
  "endLongitude": -74.0062     ← Optional
}

Response (200 OK):
{
  "success": true,
  "data": {
    "rideId": 456,
    "userId": 123,
    "bikeId": "BIKE_001",
    "startTime": "2024-05-11T14:30:00",
    "endTime": "2024-05-11T14:42:30",
    "durationMinutes": 12,
    "cost": "4.30",
    "paymentStatus": "COMPLETED",
    "status": "COMPLETED"
  },
  "message": "Ride completed. Bike locked."
}

⚠️ Important: This endpoint:
  1. Validates ride exists and is ACTIVE
  2. Calculates duration: endTime - startTime
  3. Calculates cost: $2.50 + (durationMinutes × $0.15)
  4. Sends MQTT LOCK command to ESP32
  5. Updates bike status to LOCKED
  6. Returns final ride with cost

Error Responses:
- 400: Invalid ride ID, ride already completed
- 500: MQTT communication failure
```

#### 4. End Active Ride for User
```
POST /api/rides/end/user/{userId}
Authorization: Bearer {JWT_TOKEN}

Example: POST /api/rides/end/user/123

Response (200 OK):
{
  "success": true,
  "data": {
    "rideId": 456,
    "userId": 123,
    "bikeId": "BIKE_001",
    "startTime": "2024-05-11T14:30:00",
    "endTime": "2024-05-11T14:42:30",
    "durationMinutes": 12,
    "cost": "4.30",
    "paymentStatus": "COMPLETED",
    "status": "COMPLETED"
  },
  "message": "Ride completed. Bike locked."
}

Use case: If app crashes, user can end ride without rideId
```

#### 5. Get Ride History for User
```
GET /api/rides/user/{userId}
Authorization: Bearer {JWT_TOKEN}

Example: GET /api/rides/user/123

Response (200 OK):
{
  "success": true,
  "data": [
    {
      "rideId": 456,
      "bikeId": "BIKE_001",
      "startTime": "2024-05-11T14:30:00",
      "endTime": "2024-05-11T14:42:30",
      "durationMinutes": 12,
      "cost": "4.30",
      "paymentStatus": "COMPLETED",
      "status": "COMPLETED"
    },
    {
      "rideId": 455,
      "bikeId": "BIKE_002",
      "startTime": "2024-05-10T10:15:00",
      "endTime": "2024-05-10T10:35:00",
      "durationMinutes": 20,
      "cost": "5.50",
      "paymentStatus": "COMPLETED",
      "status": "COMPLETED"
    }
  ],
  "message": "Ride history retrieved"
}

Use case: Show user's past rides in history screen
```

#### 6. Get Specific Ride Details
```
GET /api/rides/{rideId}
Authorization: Bearer {JWT_TOKEN}

Example: GET /api/rides/456

Response (200 OK):
{
  "success": true,
  "data": {
    "rideId": 456,
    "userId": 123,
    "bikeId": "BIKE_001",
    "startTime": "2024-05-11T14:30:00",
    "endTime": "2024-05-11T14:42:30",
    "durationMinutes": 12,
    "cost": "4.30",
    "paymentStatus": "COMPLETED",
    "startLatitude": 40.7128,
    "startLongitude": -74.0060,
    "endLatitude": 40.7130,
    "endLongitude": -74.0062,
    "status": "COMPLETED"
  },
  "message": "Ride details retrieved"
}
```

---

## Data Models

### User Model
```
{
  "id": 123,                           ← Unique user ID
  "email": "user@example.com",         ← Unique email
  "name": "John Doe",                  ← User's full name
  "phone": "555-1234",                 ← Contact number
  "password": "hashed_password",       ← Encrypted (bcrypt)
  "role": "USER",                      ← USER or ADMIN
  "isActive": true,                    ← Account status
  "createdAt": "2024-05-01T10:00:00", ← Account creation
  "updatedAt": "2024-05-11T14:00:00"  ← Last update
}
```

### Bike Model
```
{
  "id": 1,                            ← Database ID
  "bikeId": "BIKE_001",               ← Unique bike identifier
  "status": "LOCKED",                 ← LOCKED, IN_USE, MAINTENANCE
  "qrCode": "qr_abc123def456",        ← QR code string
  "batteryLevel": 95,                 ← 0-100 percentage
  "latitude": 40.7128,                ← GPS latitude
  "longitude": -74.0060,              ← GPS longitude
  "isUsable": true,                   ← Usable status
  "currentUser": {                    ← Only when IN_USE
    "id": 123,
    "name": "John Doe"
  },
  "lastUpdated": "2024-05-11T14:30:00" ← Last status change
}
```

### Ride Model
```
{
  "id": 456,                          ← Ride ID
  "userId": 123,                      ← User who rode
  "bikeId": "BIKE_001",               ← Which bike was used
  "startTime": "2024-05-11T14:30:00", ← When ride started
  "endTime": "2024-05-11T14:42:30",   ← When ride ended
  "durationMinutes": 12,              ← endTime - startTime
  "cost": "4.30",                     ← Final cost charged
  "paymentStatus": "COMPLETED",       ← PENDING or COMPLETED
  "status": "COMPLETED",              ← IN_USE or COMPLETED
  "startLatitude": 40.7128,           ← Starting location
  "startLongitude": -74.0060,
  "endLatitude": 40.7130,             ← Ending location
  "endLongitude": -74.0062
}
```

---

## Error Handling

### Standard Error Response Format

All API errors follow this format:

```json
{
  "success": false,
  "error": true,
  "message": "Error description",
  "status": 400
}
```

### HTTP Status Codes

| Status | Meaning | Common Cause |
|--------|---------|--------------|
| **200** | OK | Request successful |
| **201** | Created | Resource created (registration) |
| **400** | Bad Request | Invalid input, missing data, bike unavailable |
| **401** | Unauthorized | Invalid/expired JWT token |
| **403** | Forbidden | User doesn't have permission |
| **404** | Not Found | Resource doesn't exist |
| **409** | Conflict | User already has active ride |
| **500** | Server Error | Backend error, MQTT failure |

### Common Error Messages

```json
// Invalid credentials
{
  "error": true,
  "message": "Invalid email or password"
}

// User already exists
{
  "error": true,
  "message": "User with email already exists"
}

// Bike not found
{
  "error": true,
  "message": "Bike not found"
}

// Bike not available
{
  "error": true,
  "message": "Bike is not available for rental"
}

// User already has active ride
{
  "error": true,
  "message": "User already has an active ride"
}

// Invalid token
{
  "error": true,
  "message": "Invalid or expired token"
}

// MQTT failure
{
  "error": true,
  "message": "Failed to send unlock command: MQTT connection lost"
}
```

---

## Integration Checklist

### Phase 1: Authentication Setup
- [ ] Implement login screen
- [ ] Store JWT token securely (use Flutter secure_storage)
- [ ] Add JWT to all API request headers
- [ ] Implement auto-logout on token expiration
- [ ] Add token refresh mechanism
- [ ] Implement registration screen
- [ ] Add password reset flow

### Phase 2: Bike Discovery
- [ ] Build bike list screen showing available bikes
- [ ] Call `GET /api/bikes/available` to get bike list
- [ ] Display bikes on map with GPS coordinates
- [ ] Filter bikes by battery level and availability
- [ ] Show bike details (battery, location, etc.)

### Phase 3: QR Code Integration
- [ ] Integrate QR code scanner library
- [ ] Add QR scan button to app
- [ ] Extract bike ID/QR code from scanned data
- [ ] Show bike details after scan (optional pre-check)

### Phase 4: Ride Flow
- [ ] After QR scan, call `POST /api/booking/scan` to unlock bike
- [ ] Store returned rideId
- [ ] Show active ride screen with timer
- [ ] Poll `GET /api/rides/active/{userId}` every 5-10 seconds
- [ ] Calculate and display real-time cost
- [ ] Add "End Ride" button
- [ ] Call `POST /api/rides/end` when user ends ride
- [ ] Show receipt screen with final cost

### Phase 5: User Features
- [ ] Build user profile screen
- [ ] Implement edit profile (name, phone)
- [ ] Add change password functionality
- [ ] Build ride history screen
- [ ] Call `GET /api/rides/user/{userId}` for history
- [ ] Show ride details on tap

### Phase 6: Error Handling & Edge Cases
- [ ] Handle network errors gracefully
- [ ] Show loading indicators
- [ ] Handle token expiration
- [ ] Handle MQTT communication failures
- [ ] Handle user already has active ride error
- [ ] Add retry logic for failed requests

### Phase 7: Advanced Features (Optional)
- [ ] Real-time location tracking
- [ ] Cost calculator (show before booking)
- [ ] Bike reviews/ratings
- [ ] Payment history
- [ ] Push notifications for ride status
- [ ] Bike favorites/saved locations

---

## Important Notes for Flutter Developers

### Token Management
```dart
// Store token securely
final secureStorage = FlutterSecureStorage();
await secureStorage.write(key: 'jwt_token', value: token);

// Retrieve token for API calls
final token = await secureStorage.read(key: 'jwt_token');

// Add to headers
final headers = {
  'Authorization': 'Bearer $token',
  'Content-Type': 'application/json',
};
```

### Real-time Cost Calculation
```dart
// Use this formula to calculate cost while ride is active
Duration elapsed = DateTime.now().difference(startTime);
int minutes = elapsed.inMinutes;
double cost = 2.50 + (minutes * 0.15);

// Update UI every second
Timer.periodic(Duration(seconds: 1), (_) {
  setState(() {
    cost = calculateCost();
  });
});
```

### Polling for Active Ride
```dart
// Poll every 10 seconds to get updated ride info
Timer.periodic(Duration(seconds: 10), (timer) {
  getActiveRide(userId).then((ride) {
    if (ride != null) {
      setState(() {
        activeRide = ride;
        currentCost = calculateCost();
      });
    }
  });
});
```

### Base URL Configuration
```
Development: http://localhost:8080
Production: https://smart-bike-rental-backend.onrender.com
```

---

## API Endpoints Quick Reference

| Method | Endpoint | Purpose |
|--------|----------|---------|
| **AUTH** | | |
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login user |
| POST | `/api/auth/forgot-password` | Request password reset |
| POST | `/api/auth/reset-password` | Reset password with code |
| GET | `/api/auth/profile` | Get user profile |
| PUT | `/api/auth/profile` | Update user profile |
| POST | `/api/auth/change-password` | Change password |
| **BIKES** | | |
| GET | `/api/bikes/available` | Get available bikes |
| GET | `/api/bikes/qr/{qrCode}` | Get bike by QR code |
| GET | `/api/bikes/{bikeId}` | Get bike details |
| **BOOKING** | | |
| POST | `/api/booking/scan` | **Main booking endpoint** |
| **RIDES** | | |
| POST | `/api/rides/start` | Start a ride |
| GET | `/api/rides/active/{userId}` | Get active ride |
| POST | `/api/rides/end` | End a ride |
| GET | `/api/rides/user/{userId}` | Get ride history |
| GET | `/api/rides/{rideId}` | Get ride details |

---

**End of API Flow Guide**

Last Updated: May 11, 2024
Version: 1.0
