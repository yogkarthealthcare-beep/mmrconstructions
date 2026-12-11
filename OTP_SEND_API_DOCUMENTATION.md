# MMR Constructions — Send OTP API Documentation

> **Scope:** यह डॉक्यूमेंट MMR Constructions के Angular Frontend (`mmrconstructions-main`) और Backend (`mmrconstructionsApi`) में मौजूद **केवल OTP Send करने वाली APIs** का पूरा विवरण देता है (Verify / Reset steps इसमें शामिल नहीं हैं)।

---

## Base Configuration (Frontend Reference)

- **Production Base URL:** `https://api.mmrconstructions.in`
- **Source Files (Frontend):**
  - `src/environments/environment.ts` (`apiBaseUrl`)
  - `src/app/services/api.service.ts` (`sendOtp`, `forgotPassword`, `investorForgotPassword`)
  - `src/app/services/two-factor.service.ts` (`sendTestOtp`)
  - `src/app/pages/login/login.component.ts`
  - `src/app/pages/register/register.component.ts`
  - `src/app/pages/forgot-password/forgot-password.component.ts`
  - `src/app/pages/verify-otp/verify-otp.component.ts`
  - `src/app/admin/test-otp/test-otp.component.ts`

---

## कौन-सी API कब यूज़ करें? (Quick Comparison)

| API Endpoint | Use Case | Auth Required? | Frontend Call Site |
|---|---|---|---|
| `POST /api/auth/send-otp` | **सामान्य Mobile SMS OTP भेजने के लिए** (Login / Registration / General) | ❌ No (Public) | `ApiService.sendOtp()` |
| `POST /api/admin/test-otp/send` | **Admin Panel से 2Factor AUTOGEN Test SMS/OTP भेजने के लिए** | ✅ Yes (Admin Bearer Token) | `TwoFactorService.sendTestOtp()` |
| `POST /api/auth/forgot-password` | User / Investor Password Reset के लिए OTP भेजने हेतु | ❌ No (Public) | `ApiService.forgotPassword()` |
| `POST /api/auth/resend-sms-otp` | Pending Registration पर दोबारा SMS OTP भेजने के लिए | ❌ No (Public) | `VerifyOtpComponent.resendMobile()` |
| `POST /api/auth/resend-email-otp` | Pending Registration पर दोबारा Email OTP भेजने के लिए | ❌ No (Public) | `VerifyOtpComponent.resendEmail()` |

> **सुझाव:** यदि आपको किसी भी बाहर की ऐप / स्क्रीन से बिना Admin लॉगिन के किसी मोबाइल नंबर पर SMS OTP भेजना है, तो **API #1 (`POST /api/auth/send-otp`)** सबसे मुख्य और डायरेक्ट API है। यदि आपको Admin Token के साथ 2Factor AUTOGEN OTP भेजना है (जहां response में `session_id` मिलता है), तो **API #2 (`POST /api/admin/test-otp/send`)** यूज़ करें।

---

## 1. Primary Send OTP API (Public — Mobile SMS OTP)

यह API यूज़र के मोबाइल नंबर पर 6-digit SMS OTP भेजती है (2Factor SMS Gateway के माध्यम से)।

### Endpoint
```http
POST https://api.mmrconstructions.in/api/auth/send-otp
```

### Headers
```http
Content-Type: application/json
```

### Request Body Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `mobile_no` | `string` | **Yes** | — | 10-digit Indian mobile number (`6`, `7`, `8`, या `9` से शुरू होने वाला)। Leading `0` या `91` को backend अपने आप normalize कर लेता है। |
| `purpose` | `string` | No | `"Login"` | OTP का उद्देश्य (जैसे `"Login"`, `"Registration"`)। यह `otp_log` टेबल में स्टोर होता है। |

### Example Request (`cURL`)
```bash
curl -X POST "https://api.mmrconstructions.in/api/auth/send-otp" \
  -H "Content-Type: application/json" \
  -d '{
    "mobile_no": "9876543210",
    "purpose": "Login"
  }'
```

### Example Request (`JavaScript / fetch`)
```javascript
const response = await fetch("https://api.mmrconstructions.in/api/auth/send-otp", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    mobile_no: "9876543210",
    purpose: "Login"
  })
});

const result = await response.json();
console.log(result);
```

### Example Usage in Angular Frontend (`ApiService`)
```typescript
this.api.sendOtp('9876543210', 'Login').subscribe({
  next: (res: any) => {
    if (res?.data?.otpBypassed) {
      // Admin settings में SMS OTP disabled है
    } else {
      // OTP सफलतापूर्वक भेजा गया
    }
  },
  error: (err: any) => {
    console.error(err?.error?.message || 'Failed to send OTP');
  }
});
```

### Responses

#### 1) Success — OTP Sent (`200 OK`)
```json
{
  "success": true,
  "message": "OTP sent successfully via SMS text message.",
  "data": {
    "mobile_no": "9876543210"
  }
}
```

#### 2) Success — SMS OTP Disabled in Admin Control (`200 OK`)
```json
{
  "success": true,
  "message": "SMS OTP is disabled. Bypassing.",
  "data": {
    "otpBypassed": true
  }
}
```

#### 3) Validation Error (`400 Bad Request`)
```json
{
  "success": false,
  "message": "mobile_no required"
}
```

#### 4) SMS Dispatch Failure (`502 Bad Gateway`)
```json
{
  "success": false,
  "message": "Please enter a valid 10-digit Indian mobile number (e.g. 9876543210)."
}
```
*(अन्य 502 संभावित कारण: 2Factor API Key configured न होना, balance कम होना, या 2Factor network timeout)*

### Important Notes (`POST /api/auth/send-otp`)
- OTP की वैधता **10 मिनट** होती है।
- नया OTP भेजने पर उसी `mobile_no` और `purpose` के पुराने unused OTPs अपने आप invalidate (`is_used = TRUE`) हो जाते हैं।
- Backend 2Factor के approved DLT template **`OTP Verification`** (`Header: MMRCTN`, `CT ID: 1077327240019`, `PE ID: 1001269604652842094`) से केवल **SMS** भेजता है (कोई voice call fallback नहीं)।
- इसके लिए **Control Settings (`sms_otp_enabled`)** का ON होना आवश्यक है, वरना `{ otpBypassed: true }` लौटता है।

---

## 2. Admin Test SMS / OTP Send API (Admin Auth Required)

यह API Admin Panel (`Test OTP & SMS Templates`) में यूज़ होती है और 2Factor की **AUTOGEN** SMS OTP route का उपयोग करती है, जिसमें `session_id` वापस मिलता है।

### Endpoint
```http
POST https://api.mmrconstructions.in/api/admin/test-otp/send
```
*(Backend Alias: `/api/test-otp/send`)*

### Headers
```http
Content-Type: application/json
Authorization: Bearer <ADMIN_JWT_TOKEN>
```
*(Admin Token प्राप्त करने के लिए `POST /api/admin/auth/login` का उपयोग होता है।)*

### Request Body Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `mobile` | `string` | **Yes** | — | 10-digit Indian mobile number (`^[6-9]\d{9}$`, optional `0` / `91` prefix allowed)। |
| `template` | `string` | No | `"OTP Verification"` | Approved DLT template नाम। OTP भेजने के लिए नीचे दिए गए 2 OTP templates में से चुनें: |

#### OTP DLT Templates:
1. `"OTP Verification"` — Header: `MMRCTN` | CT ID: `1077327240019`
   - *Message:* `MMR Construction and Developers: Your OTP for mobile number verification is {#var#}. This OTP is valid for 10 minutes. Please do not share it with anyone.`
2. `"Forgot Password OTP"` — Header: `MMRCTN` | CT ID: `1077411370018`
   - *Message:* `MMR Construction and Developers: Your OTP to reset your account password is {#var#}. This OTP is valid for 10 minutes. Please do not share it with anyone.`

> **Note:** Frontend `TwoFactorService.sendTestOtp(mobile, template, customVars)` में `customVars` पैरामीटर भी पास करता है, हालांकि वर्तमान backend route (`routes/twoFactor.routes.js`) केवल `mobile` और `template` को ही read करता है।

### Example Request (`cURL`)
```bash
curl -X POST "https://api.mmrconstructions.in/api/admin/test-otp/send" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ADMIN_JWT_TOKEN" \
  -d '{
    "mobile": "9876543210",
    "template": "OTP Verification"
  }'
```

### Example Usage in Angular Frontend (`TwoFactorService`)
```typescript
this.twoFactorService.sendTestOtp('9876543210', 'OTP Verification').subscribe({
  next: (res) => {
    console.log('Session ID:', res.data.session_id);
    console.log('Masked Mobile:', res.data.mobile_masked);
  },
  error: (err) => {
    console.error(err?.error?.message || 'Failed to send test OTP');
  }
});
```

### Responses

#### 1) Success (`200 OK`)
```json
{
  "success": true,
  "message": "Test OTP sent successfully.",
  "data": {
    "success": true,
    "message": "Test SMS sent successfully using approved template \"OTP Verification\".",
    "provider": "2Factor",
    "delivery_channel": "SMS",
    "session_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "is_otp_route": true,
    "mobile_masked": "98******10",
    "template": "OTP Verification",
    "template_id": "OTP Verification",
    "pe_id": "1001269604652842094",
    "ct_id": "1077327240019",
    "dlt_template_id": "1077327240019",
    "header": "MMRCTN",
    "sender_id": "MMRCTN Service",
    "content_type": "Implicit",
    "message_content": "MMR Construction and Developers: Your OTP for mobile number verification is {#var#}. This OTP is valid for 10 minutes. Please do not share it with anyone.",
    "placeholder": "{#var#} = OTP"
  }
}
```

#### 2) Error (`400 Bad Request` / `401 Unauthorized`)
- Invalid / missing mobile number: `Please enter a valid 10-digit Indian mobile number (e.g. 9876543210).`
- Rate limit / Cooldown active (**30 seconds per mobile**): `Please wait <N> seconds before sending another test SMS to this number.`
- Missing/Expired Admin Token (`401`): `Admin login required` या `Invalid or expired admin token`

---

## 3. Other Send OTP Endpoints in Frontend (Reference)

### A. Forgot Password OTP (`POST /api/auth/forgot-password`)
- **Use Case:** रजिस्टर्ड यूज़र (या इन्वेस्टर) के पासवर्ड रीसेट के लिए SMS और Email दोनों पर 6-digit OTP भेजता है।
- **Auth:** Public (No token)
- **Parameters (`JSON`):**
  - `email` (`string`) **या** `mobile_no` (`string`) *(Backend में `identifier` भी accepted है)*
- **Example Body:**
  ```json
  { "email": "user@example.com" }
  ```
  या
  ```json
  { "mobile_no": "9876543210" }
  ```
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Password reset OTP sent successfully via SMS text message.",
    "data": {
      "email": "user@example.com",
      "mobile_no": "9876543210"
    }
  }
  ```

### B. Pending Registration Resend SMS / Email OTP
केवल उन यूज़र्स के लिए जिनकी एंट्री `pending_registrations` टेबल में मौजूद है (**180 seconds / 3 minutes cooldown**):
- **SMS Resend:** `POST https://api.mmrconstructions.in/api/auth/resend-sms-otp`
- **Email Resend:** `POST https://api.mmrconstructions.in/api/auth/resend-email-otp`
- **Parameters (`JSON`):**
  ```json
  {
    "email": "user@example.com",
    "mobile": "9876543210"
  }
  ```
