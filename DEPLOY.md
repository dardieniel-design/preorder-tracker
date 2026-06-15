# 🚀 วิธี Deploy + ตั้ง Cloudflare Zero Trust

## โครงสร้างไฟล์
```
preorder-app/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx
    └── App.jsx   ← แก้ไขข้อมูลที่นี่
```

---

## ขั้นที่ 1 — อัปโหลดขึ้น GitHub

1. ไปที่ https://github.com → New repository
2. ตั้งชื่อ เช่น `preorder-tracker` → Create
3. อัปโหลดทุกไฟล์ในโฟลเดอร์ `preorder-app/` ขึ้นไป
   - ลากวางได้เลย หรือใช้ GitHub Desktop

---

## ขั้นที่ 2 — Deploy บน Cloudflare Pages

1. ไปที่ https://pages.cloudflare.com
2. กด **Create a project** → Connect to Git
3. เลือก repo `preorder-tracker`
4. ตั้งค่า build:
   - **Framework preset:** Vite
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
5. กด **Save and Deploy** → รอ 1-2 นาที
6. ได้ URL เช่น `preorder-tracker.pages.dev` ✅

---

## ขั้นที่ 3 — ตั้ง Cloudflare Zero Trust (ป้องกันหน้า Admin)

> ทำแค่ครั้งเดียว ปลอดภัยระดับ enterprise ฟรี!

1. ไปที่ https://one.dash.cloudflare.com
2. เมนูซ้าย: **Access** → **Applications** → **Add an application**
3. เลือก **Self-hosted**
4. กรอก:
   - **Application name:** PreOrder Admin
   - **Application domain:** `preorder-tracker.pages.dev`
   - **Path:** `/` (ใส่ `admin` ก็ได้ถ้าแยก path)
5. กด Next → **Add a policy**
6. ตั้งค่า policy:
   - **Policy name:** Owner only
   - **Action:** Allow
   - **Include:** Emails → ใส่ email ของตัวเอง
7. กด Save

**ผลลัพธ์:** ใครเข้าหน้า Admin จะเจอหน้า Cloudflare ขอ email → ส่ง OTP → เฉพาะ email ที่อนุญาตเท่านั้นถึงจะเข้าได้

---

## สรุปความปลอดภัย

| ชั้น | วิธี | ใครผ่าน |
|------|------|---------|
| ชั้น 1 | Cloudflare Zero Trust | ต้องเป็น email ที่อนุญาต |
| ชั้น 2 | Login form ใน app | ต้องรู้ username + password |

แม้ใครรู้ URL ก็ยังผ่านชั้น 1 ไม่ได้ก่อน 🔒
