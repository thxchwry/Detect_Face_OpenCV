# Smart Face Recognition Door Access System 🚪🔐

โปรเจกต์นี้เป็นระบบควบคุมการเข้า-ออกประตูอัจฉริยะ โดยใช้เทคโนโลยี **Computer Vision** และ **Machine Learning** เพื่อจดจำใบหน้า ระบุตัวตน และตรวจจับคนแปลกหน้าแบบเรียลไทม์ พร้อมระบบแจ้งเตือนและเก็บประวัติการเข้า-ออก

---

## 🔍 ภาพรวมของโปรเจกต์

ระบบถูกพัฒนาด้วย **OpenCV** สำหรับการตรวจจับและรู้จำใบหน้า เมื่อระบบจดจำใบหน้าที่ลงทะเบียนไว้ได้ จะจำลองการปลดล็อกประตูอัตโนมัติ แต่หากพบใบหน้าที่ไม่รู้จัก (Unknown) ติดต่อกัน ระบบจะทำการแอบถ่ายภาพและส่ง Email แจ้งเตือนความปลอดภัยให้ผู้ดูแลระบบทันที

---

## 🛠️ เทคโนโลยีที่ใช้

- OpenCV (Face Detection & Recognition)
- LBPH Face Recognizer
- Pandas (Data Analysis & Log Filtering)
- Python `smtplib` (Email Notification)
- Python
