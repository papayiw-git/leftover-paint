# LeftoverPaint

[English](README.md) | [ไทย](README.th.md)

LeftoverPaint คือ prototype เว็บแอปสมุดบันทึกสีบ้านแบบ mobile first สำหรับเก็บว่าห้องไหนใช้สีหรือวัสดุอะไร เช่น ยี่ห้อ ชื่อสี รหัสสี ความเงา ร้านที่ซื้อ swatch สี รูปอ้างอิง และโน้ตเพิ่มเติม

Repository: https://github.com/papayiw-git/leftover-paint  
Release: https://github.com/papayiw-git/leftover-paint/releases/tag/v0.1.0

> สถานะ: functional browser prototype พร้อมไฟล์ทิศทางดีไซน์ ไฟล์ `LeftoverPaint App.dc.html` คือแอปหลักที่ใช้งานได้ ส่วน `LeftoverPaint.dc.html` คือบอร์ดดีไซน์สองแนวทาง

## ภาพประกอบ

![LeftoverPaint design overview](screenshots/leftover-paint-design-overview-th.png)

| รายการห้อง | รายละเอียดห้อง | ฟอร์มแก้ไข |
| --- | --- | --- |
| ![LeftoverPaint room list](screenshots/leftover-paint-app-list-th.png) | ![LeftoverPaint room detail](screenshots/leftover-paint-room-detail-th.png) | ![LeftoverPaint edit form](screenshots/leftover-paint-edit-form-th.png) |

## ไฟล์ที่ส่งมอบ

| ไฟล์ | ใช้ทำอะไร | จำเป็นต่อการรัน |
| --- | --- | --- |
| `LeftoverPaint App.dc.html` | prototype แอปหลัก มีข้อมูลห้อง ของใช้ในบ้าน ค้นหา รายละเอียด เพิ่ม แก้ไข และลบ | ใช่ |
| `LeftoverPaint.dc.html` | บอร์ดดีไซน์สองแนวทาง คือ Logbook และ Color catalog | ไม่บังคับ |
| `image-slot.js` | คอมโพเนนต์ช่องรูปอ้างอิงในแอปหลัก | ใช่ |
| `support.js` | runtime ของ Design Component สำหรับเปิดไฟล์ `.dc.html` | ใช่ |
| `README.md` / `README.th.md` | เอกสารภาษาอังกฤษและภาษาไทย | ไม่ |

## ฟีเจอร์หลัก

- เก็บข้อมูลสีของแต่ละห้อง เช่น ยี่ห้อ ชื่อสี รหัสสี ความเงา ร้านที่ซื้อ swatch รูป และโน้ต
- เก็บข้อมูลวัสดุในบ้าน เช่น พื้น กระเบื้อง วอลเปเปอร์ หรือวัสดุซ่อมแซมอื่น ๆ
- ค้นหาห้องด้วยชื่อห้อง ยี่ห้อ รหัสสี หรือชื่อสี
- เพิ่ม แก้ไข และลบรายการได้ใน prototype
- เลือกสีจาก preset หรือ color picker ได้
- สลับภาษาไทยและอังกฤษ โดยจำภาษาที่เลือกไว้ใน `localStorage`

## วิธีรัน

1. เก็บ `LeftoverPaint App.dc.html`, `LeftoverPaint.dc.html`, `image-slot.js` และ `support.js` ไว้ในโฟลเดอร์เดียวกัน
2. เปิด `LeftoverPaint App.dc.html` ด้วยเบราว์เซอร์รุ่นใหม่
3. รูปตัวอย่างของห้องใช้ URL จาก Unsplash จึงต้องต่ออินเทอร์เน็ตจึงจะแสดงรูปตัวอย่างครบ

## ข้อมูลและส่วนที่จำลอง

แอปหลักเก็บข้อมูลห้องและวัสดุใน localStorage ด้วย key `leftoverpaint.entities.v3` และเก็บภาษาที่เลือกด้วย key `leftoverpaint.lang`

`image-slot.js` รองรับช่องลากรูปสำหรับรูปอ้างอิง ถ้านำไปทำ production ควรต่อระบบเก็บรูปจริงเพิ่ม ส่วนรูปตัวอย่างใน prototype มาจาก URL ภายนอก

เวอร์ชันนี้ยังไม่มี onboarding, หน้า error, desktop companion layout, service worker, notification, account sync หรือ backend storage

## License

MIT License ดูรายละเอียดใน [LICENSE](LICENSE)
