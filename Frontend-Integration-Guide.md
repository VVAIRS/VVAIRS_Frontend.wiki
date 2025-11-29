# 🚀 Frontend Integration Guide

This guide covers **only the pages you currently have developed**:

* **Signup Page**
* **Login Page**

It explains how these two pages interact with your backend API.

Future pages (Dashboard, Upload Page, Job Status Page, etc.) will be added later.

---

# 📌 1. Environment Setup

Create a `.env` file:

```
VITE_API_BASE_URL="https://your-backend-domain.com/api"
```

Use it like this:

```js
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL;
```

---

# 📌 3. Signup Flow

Your Signup page already performs **two steps**:

1. **Send signup data** → backend emails an OTP code.
2. **Verify OTP** → backend creates user + returns token.

## 🔹 Step 1: Send Signup Data

```js
await api.post('/auth/signup', {
  username,
  email,
  password,
});
```

Response example:

```json
{
  "ok": true,
  "message": "Verification code sent to email"
}
```

## 🔹 Step 2: Verify OTP

```js
const res = await api.post('/auth/verify', {
  email,
  code,
});

localStorage.setItem('token', res.data.token);
```

If successful, user should be redirected to the **DashboardPage** (when created).

---

# 📌 4. Login Flow

Your Login page calls:

```js
const res = await api.post('/auth/login', formData);
localStorage.setItem('token', res.data.token);
```

Response example:

```json
{
  "ok": true,
  "user": { ... },
  "token": "abc123"
}
```

On success, navigate:

```js
navigate('/DashboardPage');
```

(The dashboard will be built later.)

---

# 📌 5. Basic Auth Guard (Optional for Now)

Once you create new pages, use this to block access without login:

```js
if (!localStorage.getItem('token')) {
  navigate('/login');
}
```

---

# 📌 6. Current Project Folder Structure

This matches your screenshot:

```
project/
  public/
  src/
    pages/
      SignupPage.jsx
      LoginPage.jsx
    api/
      axiosInstance.js
  .env
  vite.config.js
```

---

# 📌 7. What’s Next? (For Future Docs)

When you build these pages, I will document them:

* DashboardPage → Show jobs, stats
* UploadPage → Upload resumes & job description
* JobStatusPage → Poll status
* CandidatesPage → Show ranked candidates
* SettingsPage → Credit info, Stripe purchase

But for now, your documentation **only covers Login & Signup**, as requested.

---

# 🎉 End of Current Frontend Integration Guide
