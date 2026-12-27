RAYONG BADMINTON - SUPABASE BRANCH/Court CONNECTION TEST

ไฟล์ในชุดนี้
- index.html: หน้าเว็บ V4.21 ที่ปรับให้อ่านรายชื่อสาขาและจำนวนคอร์ทจาก Supabase
- supabase-config.js: ไฟล์ตั้งค่า Project URL และ Publishable Key

วิธีติดตั้ง
1) เปิด supabase-config.js
2) แทน YOUR_SUPABASE_PROJECT_URL ด้วย Project URL ของ Supabase
3) แทน YOUR_SUPABASE_PUBLISHABLE_KEY ด้วย Publishable Key (หรือ anon key แบบเก่า)
4) ห้ามใช้ Secret Key หรือ service_role ในไฟล์หน้าเว็บ
5) อัปโหลด index.html และ supabase-config.js ไปที่ระดับบนสุด (root) ของ GitHub Repository โดยแทนที่ index.html เดิม
6) Commit changes และรอ Cloudflare deploy
7) เปิดเว็บไซต์หลัก ตรวจแถบสถานะด้านล่าง ควรขึ้น 'Supabase เชื่อมต่อแล้ว · 4 สาขา 31 คอร์ท'

ขอบเขตของรุ่นนี้
- เชื่อม Supabase เพื่ออ่านสาขาและจำนวนคอร์ทเท่านั้น
- การจอง, การล็อกสนาม, คูปอง, การชำระเงิน และข้อมูลสมาชิกยังไม่ได้ย้ายออกจาก localStorage
- Login ถูกปิดในชุดทดสอบนี้เพื่อไม่ให้ใช้บัญชี Demo ที่ฝังในโค้ด
- ห้ามเปิดรับจองหรือรับเงินจริงจนกว่าจะย้ายการทำรายการทั้งหมดไป Backend และทดสอบ RLS/สิทธิ์ครบถ้วน
