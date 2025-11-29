# 📄 API Data Contracts

This page defines all request and response schemas used across the API. These schemas are based on the backend Pydantic models and represent the exact structure that the frontend should expect.

---

## 🧍‍♂️ User & Auth Schemas

### **SignupRequest**

```json
{
  "username": "string",
  "email": "user@example.com",
  "password": "string"
}
```

### **LoginRequest**

```json
{
  "email": "user@example.com",
  "password": "string"
}
```

### **VerifyEmailRequest**

```json
{
  "email": "user@example.com",
  "code": "123456"
}
```

### **ForgotPasswordRequest**

```json
{
  "email": "user@example.com"
}
```

### **ResetPasswordRequest**

```json
{
  "email": "user@example.com",
  "code": "123456",
  "new_password": "string"
}
```

### **UserResponse**

```json
{
  "id": "string",
  "username": "string",
  "email": "string",
  "is_verified": true,
  "free_trial_remaining": 50,
  "paid_credits": 0
}
```

### **AuthResponse**

```json
{
  "ok": true,
  "message": null,
  "user": { ...UserResponse },
  "token": "jwt-token-string"
}
```

---

## 📁 Job & Upload Schemas

### **JobUploadRequest**

```json
{
  "title": "string",
  "jd_text": "string"
}
```

### **JobUploadResponse**

```json
{
  "ok": true,
  "message": null,
  "job_id": "string"
}
```

### **JobStatusResponse**

```json
{
  "ok": true,
  "message": null,
  "status": "queued | processing | completed | failed",
  "job_id": "string",
  "title": "string",
  "tokens_used": 0,
  "cost": 0.0,
  "created_at": "2025-01-01T00:00:00Z"
}
```

### **JobStatsResponse**

```json
{
  "ok": true,
  "message": null,
  "stats": {
    "tokens_used": 0,
    "cost": "0.00",
    "remaining_balance": 0,
    "total_candidates": 0
  }
}
```

---

## 👤 Candidate Schemas

### **CandidateResponse**

```json
{
  "id": "string",
  "name": "string",
  "email": "string | null",
  "phone": "string | null",
  "experience_years": 0,
  "skills": "string",
  "match_score": 0.0,
  "status": "shortlisted | under_review | not_qualified",
  "reasoning": "string | null"
}
```

---

## 💳 Billing Schemas

### **PaymentIntentResponse**

```json
{
  "ok": true,
  "message": null,
  "client_secret": "string",
  "payment_intent_id": "string"
}
```

### **SubscriptionResponse**

```json
{
  "ok": true,
  "message": null,
  "status": "free_trial | active | inactive",
  "credits_remaining": 0,
  "free_trial_remaining": 0,
  "paid_credits": 0
}
```

---

## 📤 Export Schemas

### **ExportRequest**

```json
{
  "format": "csv | xlsx",
  "candidates": ["shortlisted"]
}
```

---

## ⚙️ Processing Status

### **ProcessingStatusResponse**

```json
{
  "ok": true,
  "message": null,
  "job_id": "string",
  "status": "queued | processing | completed | failed",
  "progress": 75,
  "current_step": "LLM Scoring",
  "estimated_completion": "2025-01-01T00:10:00Z"
}
```

---

## ❌ Error Schemas

### **ErrorResponse**

```json
{
  "ok": false,
  "error": "string",
  "detail": "string | null"
}
```

### **FileValidationError**

```json
{
  "filename": "string",
  "error": "string"
}
```

### **UploadValidationResponse**

```json
{
  "ok": true,
  "message": null,
  "valid_files": ["resume1.pdf"],
  "invalid_files": [
    {
      "filename": "badfile.txt",
      "error": "Unsupported file type"
    }
  ],
  "total_files": 2,
  "estimated_credits": 5
}
```

---

## 📈 Analytics Schemas

### **MatchDistribution**

```json
{
  "low": 0,
  "medium": 0,
  "high": 0,
  "excellent": 0
}
```

### **JobAnalytics**

```json
{
  "total_candidates": 10,
  "shortlisted_count": 3,
  "average_match_score": 76.5,
  "match_distribution": { ...MatchDistribution },
  "processing_time_seconds": 30
}
```

### **DashboardStats**

```json
{
  "tokens_used": 23000,
  "cost": "0.12",
  "remaining_balance": 100,
  "total_candidates": 250,
  "total_jobs": 12,
  "avg_match_score": 72.3
}
```

---

## ⚙️ User Settings Schemas

### **UserSettings**

```json
{
  "email_notifications": true,
  "score_threshold": 85.0,
  "auto_shortlist": true
}
```

### **ScoringWeights**

```json
{
  "skills_weight": 0.6,
  "experience_weight": 0.3,
  "education_weight": 0.1
}
```

---

# ✅ End of API Data Contracts

Proceed to **Frontend Integration Guide** next.
