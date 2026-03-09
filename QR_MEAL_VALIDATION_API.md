# QR-Based Meal Validation System API Documentation

## Overview
This system enables students to generate one-time QR tokens on their mobile app for meal validation at scanner machines in dining outlets.

---

## 1️⃣ Generate QR Token

Client (mobile app) requests a one-time QR token before showing QR code.

### Endpoint
```
POST /api/meal/generate-qr
```

### Request Body
```json
{
  "resident_id": 421,
  "subscription_id": 9832,
  "meal_for": "lunch",
  "meal_type": "subscription"
}
```

### Success Response
```json
{
  "status": "success",
  "qr_token": "F8Ks91XQa",
  "expires_at": "2026-03-09T12:30:00"
}
```

**QR Code Display:**

![QR Code](https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=F8Ks91XQa)

### Failure Response
```json
{
  "status": "failed",
  "reason": "not_eligible_for_meal"
}
```

### Backend Actions
- Validate subscription
- Check meal eligibility
- Generate short random token
- Store in database

---

## 2️⃣ Validate QR (Scanner Machine)

Scanner reads QR code and sends token to server for validation.

### Endpoint
```
POST /api/meal/validate
```

### Request Body
```json
{
  "token": "F8Ks91XQa",
  "device_id": "outlet3_machine1",
  "customer_id": 421
}
```

### Success Response
```json
{
  "status": "success",
  "student": {
    "id": 421,
    "name": "Rahul Das",
    "photo": "https://server.com/photos/421.jpg"
  },
  "meal": {
    "type": "lunch",
    "booking_time": "2026-03-09T12:15:00",
    "outlet": "Hostel Mess A"
  }
}
```

### Failure Response Examples

**Token already used:**
```json
{
  "status": "failed",
  "reason": "already_redeemed"
}
```

**Token expired:**
```json
{
  "status": "failed",
  "reason": "token_expired"
}
```

**Invalid token:**
```json
{
  "status": "failed",
  "reason": "invalid_token"
}
```

**Wrong outlet:**
```json
{
  "status": "failed",
  "reason": "wrong_outlet"
}
```

### Backend Actions
Server must atomically:
1. Validate token
2. Check expiry
3. Check outlet match
4. Mark token as used
5. Return student data

---

## 3️⃣ Scan Log API (Scanner Machine)

After printing receipt, machine logs transaction result for auditing.

### Endpoint
```
POST /api/meal/scan-log
```

### Request Body
```json
{
  "token": "F8Ks91XQa",
  "device_id": "outlet3_machine1",
  "customer_id": 421,
  "receipt_printed": true,
  "timestamp": "2026-03-09T12:20:10"
}
```

### Success Response
```json
{
  "status": "logged"
}
```

### Backend Actions
- Store scan log for auditing

---

## 4️⃣ QR Content Format

QR code should contain only the token for faster scanning and smaller QR size:

```
F8Ks91XQa
```

**Example QR Code:**

![QR Code Example](https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=F8Ks91XQa)

**Benefits:**
- Faster scan time
- Smaller QR code
- Reduced error rate

---

## 5️⃣ Complete System Flow

```
Mobile App
    │
    │ generate QR token
    ▼
Server
    │
    │ return token
    ▼
QR shown to student
    │
    │ scan
    ▼
Scanner Machine
    │
    │ POST validate token
    ▼
Server
    │
    │ validate + consume token
    ▼
Scanner
    │
    │ display student info
    │ print receipt
    ▼
POST scan log
```

---
