# Compare Unit Report — Precise Smart TTU vs PEA Billing

รายงานเปรียบเทียบหน่วยไฟฟ้า (Import Meter 400 ตัว) รอบบิลเดือนเมษายน → พฤษภาคม 2569

## ไฟล์ใน repo

| ไฟล์ | คำอธิบาย |
|------|-----------|
| `index.html` | รายงานฉบับสมบูรณ์ (self-contained ยกเว้น Chart.js โหลดจาก CDN) |
| `README.md` | ไฟล์นี้ |

## วิธี Deploy ขึ้น GitHub Pages

1. สร้าง repo ใหม่ที่ https://github.com/new (เช่น `compare-unit-report`)
   - เลือก **Private** ได้ แต่ GitHub Pages บน private repo ต้องใช้แผน Pro/Team
   - ถ้าใช้ Free plan ให้เลือก **Public** (ข้อมูลในรายงานมี Installation No. และตำแหน่งติดตั้ง — พิจารณาความเหมาะสมก่อน)
2. อัปโหลดไฟล์ผ่านเว็บ: `https://github.com/<owner>/<repo>/upload/main`
   - ลากไฟล์ `index.html` และ `README.md` เข้าไป แล้วกด **Commit changes**
3. เปิดใช้ Pages: **Settings → Pages → Source = Deploy from a branch → Branch = main / (root) → Save**
4. รอ 1–2 นาที แล้วเปิด `https://<owner>.github.io/<repo>/`

## การตรวจสอบหลัง deploy

- เทียบไฟล์กับ `https://raw.githubusercontent.com/<owner>/<repo>/main/index.html` (ไม่มี cache) ก่อนเชื่อหน้าเว็บจริงที่อาจมี CDN lag
- เปิดหน้าเว็บแล้วตรวจว่ากราฟ 2 ตัวแสดงผล (ต้องต่ออินเทอร์เน็ตเพื่อโหลด Chart.js จาก jsdelivr)
- ทดสอบช่องค้นหาและปุ่มกรองสถานะในตาราง 400 รายการ

## อัปเดตรอบบิลถัดไป

แทนที่ `index.html` ด้วยรายงานรอบใหม่ (ชื่อไฟล์เดิม) ผ่าน upload UI เดิม — URL ไม่เปลี่ยน

---
สร้างจากไฟล์ `modify Compare unit LP.xlsx` | จัดทำ 24 ก.ค. 2569
