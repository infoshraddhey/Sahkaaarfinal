# सहकारी भंडार — Vercel Deployment

## Files
- `index.html`  — ग्राहक पोर्टल (सहकार मित्र + स्वयं बुक करें)
- `admin.html`  — स्टोर एडमिन (PIN: 1234) → yourapp.vercel.app/admin
- `manifest.webmanifest`, `sw.js`, `icons/` — PWA
- `vercel.json` — headers + clean URLs

## Deploy (2 minutes)

### Option A: Vercel CLI
```bash
npm i -g vercel
cd sahakari-bhandar
vercel          # login + deploy (preview)
vercel --prod   # production
```

### Option B: GitHub
1. Is folder ko GitHub repo me push karo
2. vercel.com → Add New Project → repo import → Deploy
   (Framework: "Other", build command: khali, output dir: khali)

## Kaise kaam karta hai (demo mode)
- Data browser ke localStorage me save hota hai — **same browser me**
  customer app aur admin app ek hi data share karte hain:
  - Customer booking kare → Admin ke "naye order" me dikhega
  - Admin status badle → Customer dashboard me update
  - Admin naya store jode / inventory toggle kare → Customer app me reflect
- Alag device/browser ka data alag rahega (ye demo hai, backend nahi)

## PWA
- Site HTTPS par khulte hi installable: Android "Add to Home screen",
  iOS Safari → Share → "Add to Home Screen"

## Demo credentials
- Admin PIN: **1234**
- OTP/SMS/Email/Payment: simulated (toasts me dikhte hain)

## Production ke liye (agla phase)
- Firebase/Firestore backend (multi-device real data)
- Password hashing + server OTP (MSG91) + Razorpay + SMTP invoice
