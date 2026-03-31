# Drone Survey: Workload Management Platform (MVP2)

แพลตฟอร์มบริหารจัดการภาระงานและควบคุมฝูงโดรนสำรวจ (Survey Drones) สำหรับโครงการนำร่องเชิงพาณิชย์ 
เน้นการจัดการสิทธิ์ผู้ใช้งาน (User Management) และการจัดสรรคิวงานที่มีประสิทธิภาพ

---

##  Overview: Q2 2026 (MVP2)
เป้าหมายหลักของไตรมาสนี้คือการพัฒนาโครงสร้างพื้นฐานให้รองรับการใช้งานจริง:
- **User Management Standards**: พัฒนาระบบจัดการสิทธิ์ผู้ใช้งานตามมาตรฐานความปลอดภัย
- **Pilot Program Support**: รองรับการทำสอบระบบกับกลุ่มผู้ใช้งานจริง (Pilot Program)
- **Fleet Workload Allocation**: ระบบกระจายงานไปยังโดรนแต่ละตัวอย่างเหมาะสม

##  Project Structure
- `/src/api`: Backend service สำหรับจัดการ Workload และ User Auth
- `/src/drone_logic`: อัลกอริทึมการคำนวณเส้นทางและสถานะโดรน
- `/web_portal`: แดชบอร์ดสำหรับผู้ควบคุมงาน (Operator Dashboard)
- `/docs`: เอกสารสรุป Meeting Minutes และผลการทดสอบ Pilot Program

##  Tech Stack (Recommended)
- **Framework**: [ระบุ เช่น Python FastAPI / Node.js]
- **Database**: PostgreSQL (สำหรับ User & Task Logs)
- **Real-time**: WebSocket (สำหรับสถานะโดรน Real-time)

##  Installation & Setup
1. **Clone the repository:**
   ```bash
   git clone [your-repository-url]
   cd drone-survey-platform
