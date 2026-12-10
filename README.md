# ระบบรายงานกิจกรรมและประเมินโครงการ (ActivityReport)

หน้าเว็บ Frontend สำหรับโฮสต์บน **GitHub Pages** (ไม่มีแถบแจ้งเตือนของ Google Apps Script) โดยเชื่อมต่อฐานข้อมูล **Google Sheets** และ **Google Drive** ผ่าน Google Apps Script API

## โครงสร้างไฟล์
- `index.html` — หน้าเว็บแอปพลิเคชันหลัก (React + Tailwind CSS)
- `config.js` — ไฟล์กำหนด `window.GAS_API_URL` สำหรับเชื่อมต่อ Google Apps Script Web App
- `.nojekyll` — ปิดการประมวลผล Jekyll บน GitHub Pages เพื่อให้อัปเดตหน้าเว็บได้ทันที

## ขั้นตอนการติดตั้งและเปิดใช้งาน (3 ขั้นตอน)

### 1. อัปเดต Google Apps Script (Backend API)
1. คัดลอกโค้ดจาก `New/Code.gs.txt` ไปวางใน `Code.gs` บน Google Apps Script
2. กด **Deploy → Manage deployments → แก้ไข (Edit) → Version: New version → Deploy**
3. ตรวจสอบสิทธิ์ให้เป็น **Execute as: Me** และ **Who has access: Anyone (ทุกคน)**
4. คัดลอก **Web app URL** (ลงท้ายด้วย `/exec`)

### 2. ใส่ Web App URL ใน `config.js`
เปิดไฟล์ `config.js` แล้ววาง URL ที่คัดลอกมา:
```js
window.GAS_API_URL = 'https://script.google.com/macros/s/xxxxx/exec';
```

### 3. เปิดใช้งาน GitHub Pages
1. สร้าง Repository ใหม่บน GitHub (แบบ Public)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์ `github-pages` (`index.html`, `config.js`, `.nojekyll`, `README.md`)
3. ไปที่ **Settings → Pages → Branch: `main` / `/ (root)` → Save**
4. รอประมาณ 1–2 นาที จะได้ลิงก์ใช้งานจริง `https://<ชื่อผู้ใช้>.github.io/<ชื่อ-repo>/` โดยไม่มีแบนเนอร์ Google Apps Script
