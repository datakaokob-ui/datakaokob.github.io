# ระบบบัญชีครัวเรือน — Supabase

## 1. สร้าง Supabase Project
สร้างโปรเจกต์ใหม่ใน Supabase แล้วเปิด SQL Editor

## 2. สร้างฐานข้อมูล
เปิดไฟล์ `schema.sql` แล้ว Run ทั้งหมด

## 3. ตั้งค่า Frontend
เปิด `js/config.js` แล้วแก้:
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`

ใช้ค่า Project URL และ Publishable/anon key จาก Supabase Project Settings > API เท่านั้น

## 4. เปิดใช้งาน
สามารถเปิด `index.html` ผ่านเว็บเซิร์ฟเวอร์ เช่น VS Code Live Server หรือ deploy ไป Netlify/Vercel/GitHub Pages

## 5. ระบบที่มีให้แล้ว
- Login / Logout
- สมัครสมาชิก
- Reset Password
- Supabase Auth
- บันทึกรายรับ
- บันทึกรายจ่าย
- RLS แยกข้อมูลผู้ใช้
- Dashboard
- รายการรายวัน
- รายงานรายเดือน
- รายงานรายปี
- กราฟ Chart.js
- Responsive สำหรับมือถือ
- PWA manifest/service worker

## 6. สำคัญ
ห้ามใช้ `service_role` key ในเว็บไซต์ เพราะจะทำให้ระบบความปลอดภัยถูกเปิดเผย
