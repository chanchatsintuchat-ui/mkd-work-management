# MKD Work Management — UI Prototype v0.1

## สิ่งที่มีในชุดนี้
- Responsive UI สำหรับ PC และมือถือ
- หน้า Login ตัวอย่าง
- Dashboard
- Task Tracking แบบ Read Only
- Calendar
- Notifications
- Reports
- Team Assignment (Admin)
- User Management (Admin)
- Google Sheets Integration (หน้าจอต้นแบบ Read Only)
- Dropdown Settings (Admin)
- Roles & Permissions (ตัวอย่างเปิด/ปิดสิทธิ์)

## วิธีเปิดใช้งาน
1. แตกไฟล์ ZIP
2. เปิด `index.html` ด้วย Chrome, Edge หรือ Safari
3. กดเข้าสู่ระบบตัวอย่างเพื่อดูหน้าจอ

## ข้อจำกัดสำคัญ
นี่เป็น Front-end prototype สำหรับตรวจหน้าตาและ flow เท่านั้น:
- Login ยังเป็น Demo ไม่ได้ตรวจสอบบัญชีจริง
- ข้อมูลเป็นข้อมูลตัวอย่างที่ฝังในหน้าเว็บ
- ปุ่มจัดการบางส่วนเป็นตัวอย่าง interaction ยังไม่บันทึกลงฐานข้อมูล
- ยังไม่มี Backend / Database / Authentication จริง
- ยังไม่ได้เชื่อม Google Sheets จริง
- ยังไม่มี Push Notification หรือ Email จริง
- ยังไม่ได้ตั้งค่า Google OAuth, Apps Script trigger หรือสิทธิ์บัญชี
- ไม่มีการเขียนกลับ Google Sheets; แนวทางที่กำหนดคือ Read Only

## สเปกที่ฝ่ายพัฒนาต้องทำต่อ
1. Backend + Database
2. ระบบ Login จริง และ role-based / per-user permissions
3. Google OAuth หรือการเชื่อมต่อแบบปลอดภัยที่ให้สิทธิ์อ่านชีทเท่านั้น
4. Sheet registry และ column mapping แยกตามลูกค้า/แท็บ
5. กลไกตรวจจับงานใหม่และการเปลี่ยนแปลงจากชีท
6. Notification scheduler: ก่อน Deadline 2 วัน, 1 วัน และวัน Deadline
7. In-app, Push และ Email notification
8. Sync logs, activity logs, error handling และการป้องกันรายการแจ้งเตือนซ้ำ
9. Team Assignment: ลูกค้า × สมาชิก × ประเภทงาน
10. ทดสอบสิทธิ์ Admin/Team และ Responsive บนอุปกรณ์จริง

## กติกาธุรกิจ
- Google Sheets เป็นแหล่งข้อมูลการทำงานต้นทาง
- MKD Work Management อ่านข้อมูลจาก Google Sheets เท่านั้น
- แอปแสดงรายการงานและ Process ได้ แต่ไม่เพิ่ม/แก้ไข/อนุมัติงาน
- Admin เป็นผู้ดูแลสมาชิก การเชื่อมชีท Dropdown และ Team Assignment
- Team ทุกคนเห็นงานทุกลูกค้าเป็นค่าเริ่มต้น; Admin ปรับสิทธิ์รายบุคคลได้
- การอนุมัติงานเป็นสิทธิ์ Admin ตามข้อกำหนดปัจจุบัน
- ไม่สร้างระบบจับเวลา
