# MKD Work Management – UX/UI Source Code

แพ็กเกจนี้เป็น Frontend UX/UI Prototype สำหรับระบบ MKD Work Management จำนวน 10 หน้า สร้างด้วย React + Vite, Lucide Icons และ Recharts

## วิธีเปิดใช้งาน
1. ติดตั้ง Node.js รุ่น LTS
2. แตก ZIP
3. เปิด Terminal ในโฟลเดอร์โปรเจกต์
4. รันคำสั่ง

```bash
npm install
npm run dev
```

เปิด URL ที่ Vite แสดง (ปกติ http://localhost:5173)

## Build สำหรับทดสอบ
```bash
npm run build
npm run preview
```

## หน้าจอที่มี
1. Dashboard – KPI, กราฟแนวโน้ม, Donut, workload, task due
2. Task Tracking – Kanban และ List
3. Calendar – ปฏิทินรายเดือนและกำหนดส่ง
4. Notifications – feed และ mark-as-read
5. Reports – KPI และกราฟวิเคราะห์
6. Team Assignment – ภาระงานทีมและมอบหมายงาน (UI)
7. User Management – ผู้ใช้ บทบาท และสถานะ
8. Google Sheets Integration – การเชื่อมต่อ, sync settings, mapping
9. Dropdown Settings – หมวดหมู่และตัวเลือก
10. Roles & Permissions – permission matrix

## ข้อจำกัดที่ต้องทราบ
- ตัวเลข/รายชื่อในหน้าจอเป็น Demo Data สำหรับแสดง UX/UI เท่านั้น
- ยังไม่มี Backend, Database, Login จริง หรือ Google Sheets API
- ปุ่มบางส่วนเป็น Prototype interaction ไม่ได้บันทึกลงฐานข้อมูล
- ก่อนใช้งานจริงต้องพัฒนา API, Authentication, Backend authorization, Audit Logs, Sync Engine, Error handling และ Security tests
- Google Sheets ต้องเป็น Read-only จากแอป ห้ามเขียน/แก้ไข/ลบข้อมูลต้นฉบับ
- ตรวจสอบสิทธิ์ทั้ง Frontend และ Backend เสมอ ห้ามพึ่งการซ่อนเมนูเพียงอย่างเดียว
