# 📡 API Reference

This page lists all public API endpoints with full explanation, request, and response — **everything inside Markdown**, no outside text.

All protected endpoints require this header:

```
Authorization: Bearer <token>
```

---

## 🔐 Authentication APIs

### `POST /auth/signup`

Registers a new user and sends a verification code to their email.

#### Request

```json
{
  "username": "alice",
  "email": "alice@example.com",
  "password": "StrongPassword123!"
}
```

#### Response

```json
{
  "ok": true,
  "message": "Verification code sent to email"
}
```

---

### `POST /auth/verify`

Complete signup using the verification (OTP) code.

#### Request

```json
{
  "email": "alice@example.com",
  "code": "123456"
}
```

#### Response

```json
{
  "ok": true,
  "user": {
    "id": 1,
    "username": "alice",
    "email": "alice@example.com",
    "is_verified": true,
    "free_trial_remaining": 50, ------> need to change the free trail system into dollars as now this remains like this for testing 
    "paid_credits": 0
  },
  "token": "eyJhbGciOi..."
}
```

---

### `POST /auth/login`

Authenticate a user and return an access token.

#### Request

```json
{
  "email": "alice@example.com",
  "password": "StrongPassword123!"
}
```

#### Response

```json
{
  "ok": true,
  "user": {
    "id": 1,
    "username": "alice",
    "email": "alice@example.com",
    "is_verified": true,
    "free_trial_remaining": 50,
    "paid_credits": 0
  },
  "token": "eyJhbGciOi..."
}
```

---

### `POST /auth/forgot-password`

Send password reset code to user email.

#### Request

```json
{
  "email": "alice@example.com"
}
```

#### Response

```json
{
  "ok": true,
  "message": "If account exists, reset code will be sent"
}
```

---

### `POST /auth/reset-password`

Reset password using the verification code.

#### Request

```json
{
  "email": "alice@example.com",
  "code": "654321",
  "new_password": "NewPass@123"
}
```

#### Response

```json
{
  "ok": true,
  "message": "Password reset successfully"
}
```

---

## 📁 Upload & Job Creation

### `POST /upload`

Upload resumes + job description to create a new job.

#### Form-Data

```
title: "Senior Python Developer"
jd_text: "We are hiring..."
files: [resume1.pdf, resume2.docx]
```

#### Response

```json
{
  "ok": true,
  "job_id": "job_abc123"
}
```

---

## 📊 Job Management APIs

### `GET /job/{job_id}/status`

Get job processing status.

#### Response

```json
{
  "ok": true,
  "status": "completed",
  "job_id": "job_abc123",
  "title": "Senior Python Developer",
  "tokens_used": 1400,
  "cost": 0.03,
  "created_at": "2025-11-29T10:00:00Z"
}
```

---

### `GET /job/{job_id}/candidates`

Get ranked candidates for a job.

#### Response

```json
[
  {
    "id": "cand_001",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "9876543210",
    "experience_years": 5,
    "skills": "Python, SQL, FastAPI",
    "match_score": 86.5,
    "status": "shortlisted",
    "reasoning": "Strong alignment with JD."
  }
]
```

---

### `GET /job/stats`

Get user job statistics.

#### Response

```json
{
  "ok": true,
  "stats": {
    "tokens_used": 24000,
    "cost": "0.10",
    "remaining_balance": 80,
    "total_candidates": 120
  }
}
```

---

### `GET /job`

Get all jobs created by user.

#### Response

```json
[
  {
    "ok": true,
    "status": "completed",
    "job_id": "job_abc123",
    "title": "Backend Developer",
    "tokens_used": 2300,
    "cost": 0.05,
    "created_at": "2025-11-29T09:00:00Z"
  }
]
```

---

## 📤 Export APIs

### `GET /export/job/{job_id}/shortlisted?format=csv|xlsx`

Export shortlisted candidates.

### `GET /export/job/{job_id}/all?format=csv|xlsx`

Export all candidates.

---

## 💳 Billing APIs

### `POST /billing/create-payment-intent`

Create Stripe payment intent.

#### Request

```json
{
  "amount": 5.00
}
```

#### Response

```json
{
  "ok": true,
  "client_secret": "pi_123_secret_abc",
  "payment_intent_id": "pi_123"
}
```

---

### `GET /billing/checkout`

Return Stripe checkout session URL.

#### Response

```json
{
  "checkout_url": "https://checkout.stripe.com/..."
}
```

---

### `GET /billing/subscription`

Get user's credit balance and subscription status.

#### Response

```json
{
  "ok": true,
  "status": "free_trial",
  "credits_remaining": 120,
  "free_trial_remaining": 50,
  "paid_credits": 70
}
```
