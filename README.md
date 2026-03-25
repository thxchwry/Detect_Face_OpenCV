# Smart Face Recognition Door Access System (OpenCV + LBPH) 🚪🔐

โปรเจกต์นี้เป็นระบบควบคุมการเข้า-ออกประตูอัจฉริยะ (Smart Door Access) โดยใช้เทคโนโลยี **Computer Vision** และ **Machine Learning** เพื่อจดจำใบหน้า ระบุตัวตน และตรวจจับคนแปลกหน้าแบบเรียลไทม์ พร้อมระบบแจ้งเตือนและเก็บประวัติการเข้า-ออก

---

## 🔍 ภาพรวมของโปรเจกต์

ระบบถูกพัฒนาด้วย **OpenCV** สำหรับการตรวจจับและรู้จำใบหน้าโดยใช้อัลกอริทึม LBPH (Local Binary Patterns Histograms) เมื่อระบบจดจำใบหน้าที่ลงทะเบียนไว้ได้ จะจำลองการปลดล็อกประตูอัตโนมัติ แต่หากพบใบหน้าที่ไม่รู้จัก (Unknown) ติดต่อกัน ระบบจะทำการแอบถ่ายภาพและส่ง Email แจ้งเตือนความปลอดภัยให้ผู้ดูแลระบบทันที

โปรเจกต์นี้มีการจัดการข้อมูลแบบ Data-Driven โดยเก็บบันทึกประวัติลง CSV และใช้ Pandas กรองข้อมูล เหมาะสำหรับการนำไปประยุกต์ใช้กับระบบ Smart Home, Access Control ในออฟฟิศ หรือเป็นโปรเจกต์ด้าน Security และ AI

---

## 🛠️ เทคโนโลยีที่ใช้

- OpenCV (Face Detection & Recognition)
- LBPH Face Recognizer
- Pandas (Data Analysis & Log Filtering)
- Python `smtplib` (Email Notification)
- Python

---

## 📂 โครงสร้างโปรเจกต์โดยย่อ

```text
detect_face_opencv/
├── test06.ipynb          # โค้ดหลักของระบบ (Data Collection, Train, Detect, Log)
├── trainer/              # ไฟล์โมเดล AI ที่ผ่านการเทรนแล้ว (trainer.yml)
├── dataset/              # ภาพใบหน้าดิบของผู้ใช้ที่ลงทะเบียน
├── access_logs_data/     # ข้อมูลบันทึกการเข้า-ออกรายวัน (CSV)
├── unknown_faces/        # ภาพคนแปลกหน้าที่พยายามเข้าใช้ระบบ
└── README.md             # ไฟล์อธิบายโปรเจกต์
```
