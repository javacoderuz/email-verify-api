# ⚡ Email Verification API

Istalgan sayt, mobil ilova yoki botdan emailga 6 xonali tasdiqlash kodi (OTP) yuborish va tekshirish uchun tayyor REST API.

* **Base URL:** `https://verify.lightyer.uz`
* **API kalit olish:** Telegram [@the_Isroil](https://t.me/the_Isroil)

---

## 🚀 2 Qadamda Integratsiya

### 1️⃣ Kod yuborish:
`POST https://verify.lightyer.uz/api/v1/email/send`
* **Headers:**
  * `Content-Type: application/json`
  * `X-API-Key: SIZNING_API_KALITINGIZ`
* **Body:**
```json
{
  "email": "user@example.com"
}
```
* **Javob (200 OK):**
```json
{
  "success": true,
  "status": "OK",
  "message": "Tasdiqlash kodi yuborildi: user@example.com"
}
```

---

### 2️⃣ Kodni tekshirish:
`POST https://verify.lightyer.uz/api/v1/email/verify`
* **Headers:**
  * `Content-Type: application/json`
  * `X-API-Key: SIZNING_API_KALITINGIZ`
* **Body:**
```json
{
  "email": "user@example.com",
  "code": "123456"
}
```
* **Javob (200 OK — Tasdiqlandi):**
```json
{
  "success": true,
  "status": "VALID",
  "message": "Email muvaffaqiyatli tasdiqlandi!"
}
```

---

## 📊 Natija Statuslari (`status`):

| Status | Ma'nosi |
| :--- | :--- |
| **`VALID`** | ✅ Kod to'g'ri, tasdiqlandi |
| **`MISMATCH`** | ❌ Kod noto'g'ri |
| **`EXPIRED`** | ⏱ Kod muddati tugagan (5 daqiqa) |
| **`TOO_MANY_ATTEMPTS`** | 🚫 5 marta xato kiritildi (bloklandi) |
| **`RATE_LIMIT`** | ⏳ 1 daqiqada 1 martadan ko'p so'rov yuborildi (spam himoyasi) |
| **`UNAUTHORIZED`** | 🔑 API kalit xato yoki berilmagan (@the_Isroil) |

---

## 💻 Dasturlash Tillari bo'yicha Misollar

### 🟡 JavaScript / React / Next.js / Node.js
```javascript
const API_URL = "https://verify.lightyer.uz";
const API_KEY = "SIZNING_API_KALITINGIZ";

// 1. Kod yuborish
async function sendCode(email) {
  const res = await fetch(`${API_URL}/api/v1/email/send`, {
    method: "POST",
    headers: { "Content-Type": "application/json", "X-API-Key": API_KEY },
    body: JSON.stringify({ email })
  });
  return await res.json();
}

// 2. Kodni tekshirish
async function verifyCode(email, code) {
  const res = await fetch(`${API_URL}/api/v1/email/verify`, {
    method: "POST",
    headers: { "Content-Type": "application/json", "X-API-Key": API_KEY },
    body: JSON.stringify({ email, code })
  });
  const data = await res.json();
  return data.status === "VALID";
}
```

### 🐍 Python
```python
import requests

API_URL = "https://verify.lightyer.uz"
HEADERS = {"Content-Type": "application/json", "X-API-Key": "SIZNING_API_KALITINGIZ"}

# 1. Kod yuborish
def send_code(email):
    return requests.post(f"{API_URL}/api/v1/email/send", headers=HEADERS, json={"email": email}).json()

# 2. Kodni tekshirish
def verify_code(email, code):
    res = requests.post(f"{API_URL}/api/v1/email/verify", headers=HEADERS, json={"email": email, "code": code})
    return res.json().get("status") == "VALID"
```

### ⚙️ cURL
```bash
# Yuborish:
curl -X POST https://verify.lightyer.uz/api/v1/email/send \
  -H "Content-Type: application/json" \
  -H "X-API-Key: SIZNING_API_KALITINGIZ" \
  -d '{"email": "user@example.com"}'

# Tekshirish:
curl -X POST https://verify.lightyer.uz/api/v1/email/verify \
  -H "Content-Type: application/json" \
  -H "X-API-Key: SIZNING_API_KALITINGIZ" \
  -d '{"email": "user@example.com", "code": "123456"}'
```

---

## 📞 Bog'lanish
Yangi loyihalar uchun shaxsiy API kalit olish:  
Telegram: **[@the_Isroil](https://t.me/the_Isroil)**
