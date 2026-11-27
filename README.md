# บันทึก OT แผนก Lab

พนักงานสแกน QR ที่ห้อง Lab → กรอกงาน OT บนมือถือ → หัวหน้า (พี่แอน) ตรวจอนุมัติ → พิมพ์ใบสรุปรายเดือนตามแบบฟอร์มเดิม
โครงสร้างเดียวกับระบบอื่น: GitHub Pages + Google Apps Script + Google Sheets

| ไฟล์ | ใช้ทำอะไร |
|---|---|
| `Code.gs` | โค้ดฝั่งเซิร์ฟเวอร์ วางใน Apps Script ของชีต Lab OT |
| `index.html` | หน้าพนักงาน (เปิดจาก QR) |
| `admin.html` | หน้าหัวหน้า: ตรวจสอบ OT · ใบสรุป A4 · ตั้งค่า |
| `config.js` | ใส่ลิงก์เว็บแอป Apps Script (ลงท้าย /exec) |
| `manifest.webmanifest`, `*.png` | ไอคอน และติดตั้งเป็นแอปบนมือถือ |

## ติดตั้ง
1. ชีต **Lab OT** → Extensions → Apps Script → ลบโค้ดเดิมทั้งหมด วาง `Code.gs` → Save
2. เลือกฟังก์ชัน `setup` → Run → อนุญาตสิทธิ์
3. Deploy → New deployment → Web app · Execute as **Me** · Who has access **Anyone** → คัดลอกลิงก์ /exec
4. GitHub สร้าง repo `labot` (Public) → อัปโหลดไฟล์ทั้งหมด → Settings → Pages → Branch main → Save
5. แก้ `config.js` ให้เป็น `window.APP_API_URL = "ลิงก์ /exec";`
6. เปิด `https://larepong-create.github.io/labot/admin.html` เข้าระบบ `admin` / `admin1234` แล้วเปลี่ยนรหัสผ่านทันที (แท็บ บัญชี)

## ข้อมูล
- ชีต `OT_Entries` 1 แถว = 1 รายการ (สัตว์หลายตัวในรอบเดียวกันอยู่แถวเดียว)
- ชีต `OT_Users` ผู้ใช้ที่ตรวจสอบได้ · `OT_Settings` รายชื่อพนักงาน แพทย์ รายการตรวจ
- แก้รายชื่อพนักงาน แพทย์ รายการตรวจ ได้ที่หน้า ตั้งค่า ไม่ต้องแก้โค้ด
