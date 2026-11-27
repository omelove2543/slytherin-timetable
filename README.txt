# Slythrin Academics Timetable

## ไฟล์
- `index.html` หน้าเว็บนักเรียนและหน้า Admin
- `config.js` ตั้งค่า Supabase

## ตั้งค่า
1. เปิด `config.js` แล้วแทนที่ค่า `url` และ `key` ด้วย Project URL และ Publishable Key จาก Supabase > Project Settings > API Keys
2. ใช้ SQL สร้างตาราง `lessons` และ `admin_users` พร้อม RLS policies ตามคู่มือในแชต
3. สร้างบัญชีแอดมินใน Authentication > Users
4. เพิ่ม UUID ของบัญชีใน `public.admin_users` ผ่าน SQL Editor
5. ทดสอบเปิด `index.html` ผ่าน local web server หรือ deploy ไป Netlify

## Deploy Netlify
1. อัปโหลดทั้งโฟลเดอร์นี้ (ต้องมี index.html และ config.js อยู่ระดับบนสุด) ผ่าน Netlify manual deploy
2. เปิดลิงก์ที่ Netlify ให้
3. ทดสอบดูตารางแบบไม่ล็อกอิน และล็อกอินแอดมิน

## หมายเหตุ
- นักเรียนอ่านข้อมูลได้โดยไม่ต้องล็อกอิน
- การเพิ่ม/แก้ไข/ลบถูกจำกัดด้วย RLS ที่ฐานข้อมูล ไม่ใช่แค่การซ่อนปุ่ม
- ใช้ Supabase Publishable Key เท่านั้น ห้ามใส่ service_role หรือ Secret key ในไฟล์หน้าเว็บ
- Realtime ต้องเปิดใช้งานตาราง `lessons` ใน Supabase Database > Publications / Realtime publication
- ก่อนเปิดใช้จริง ให้ตรวจสอบ RLS policies และปิด public sign-ups ใน Authentication settings
