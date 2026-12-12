# Changelog

## [Unreleased]

### Added
- หน้าเว็บ AR แบบส่อง marker (static ล้วน สำหรับ GitHub Pages): `index.html`, `ar.html`, `marker.html`
- ใช้ A-Frame 1.3.0 + AR.js 3.4.5 เก็บไว้ใน `vendor/` และไฟล์ marker Hiro ใน `data/` ไม่โหลดจาก CDN
- โมเดลตัวอย่าง `models/duck.glb` ตั้งค่าเปลี่ยนโมเดลได้จุดเดียวในบล็อก `MODEL` ของ `ar.html`
- กดที่เป็ดแล้วเป็ดกระโดดวิ่งหนีไปจุดสุ่มรอบ marker (เปิด/ปิด และตั้งระยะได้ในบล็อก `MODEL`: `flee`, `fleeRange`, `faceOffset`)
- หน้า marker สำหรับพิมพ์ พร้อม QR code ลิงก์ไปหน้า AR (สร้างจาก URL ปัจจุบันอัตโนมัติ)
