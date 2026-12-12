# AR_TEST — ดูโมเดล 3D แบบ AR (ส่อง marker)

เว็บ static ล้วน ไม่ต้อง build — อัปทั้งโฟลเดอร์ขึ้น GitHub Pages ได้เลย
ใช้ A-Frame 1.3.0 + AR.js 3.4.5 (marker Hiro) ทุกไฟล์ library อยู่ใน `vendor/` ไม่พึ่ง CDN

| หน้า | ใช้ทำอะไร |
|---|---|
| `index.html` | หน้าแรก วิธีใช้ 3 ขั้น |
| `ar.html` | เปิดกล้อง ส่อง marker แล้วโมเดลโผล่ |
| `marker.html` | รูป marker + QR ไปหน้า AR สำหรับพิมพ์/เปิดบนจอ |

## Deploy ขึ้น GitHub Pages

1. สร้างรีโปใหม่บน GitHub เป็น **Public** (Pages ฟรีต้อง public)
2. push โฟลเดอร์นี้ขึ้น branch `main`
3. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)` → Save
4. รอ 1–2 นาที เปิด `https://<user>.github.io/<repo>/marker.html` บน PC → สแกน QR ด้วยมือถือ → ส่องรูป marker

> กล้องทำงานเฉพาะ **https** หรือ `localhost` เท่านั้น

## ทดสอบในเครื่อง

```
npx http-server -p 8080
```
เปิด `http://localhost:8080/ar.html` บน PC ที่มี webcam แล้วยกรูป `assets/hiro.png` (เปิดบนมือถือ) ให้กล้องเห็น

## เปลี่ยนโมเดล

1. วางไฟล์ `.glb` ใน `models/`
2. แก้บล็อก `MODEL` ด้านล่างของ `ar.html` (`src`, `scale`, `rotation`)
3. กดโมเดลแล้ววิ่งหนี: `flee: false` เพื่อปิด · `fleeRange` ระยะวิ่งไกลสุด · `faceOffset` ปรับถ้าโมเดลวิ่งถอยหลัง/วิ่งตะแคง

มีแต่ `.obj` / `.fbx` / `.stl` → เปิดใน Blender แล้ว File → Export → glTF 2.0 (เลือก format **glTF Binary (.glb)**)
ไฟล์ควรเล็ก (< 10 MB) เพราะมือถือโหลดผ่านเน็ต

## เครดิต

- โมเดลตัวอย่าง Duck — KhronosGroup glTF-Sample-Assets (© Sony, SCEA Shared Source License)
- Hiro marker / camera_para.dat — AR.js (MIT)
- qrcode.js — davidshimjs (MIT)
