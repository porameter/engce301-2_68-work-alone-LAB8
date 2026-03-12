LAB 7 – N-Tier Architecture with Redis Caching and Load Balancing
วิชา: ENGCE301 Software Design and Development
ชื่อ: ปรเมษฐ สุริคำ
รหัสนักศึกษา: 66543206038-2

ภาพรวมของ Lab
Lab นี้เป็นการศึกษาและลงมือทำระบบที่ออกแบบด้วย N-Tier Architecture โดยนำ Redis มาใช้เป็น Cache และใช้ Nginx เป็น Load Balancer เพื่อให้ระบบรองรับผู้ใช้ได้จำนวนมากขึ้น ทุกส่วนของระบบถูก Containerize ด้วย Docker

สถาปัตยกรรมของระบบ (N-Tier Architecture)
สิ่งที่น่าสนใจที่สุดใน Lab นี้คือการแยกระบบออกเป็น Tier ที่ชัดเจน โดยแต่ละ Tier มีหน้าที่ของตัวเองและไม่ก้าวก่ายกัน
TierComponentหน้าที่Tier 1Nginxรับ Request และกระจายงานไปยัง App ServerTier 2Node.js APIประมวลผล Business LogicTier 3aRedisเก็บข้อมูล Cache ในหน่วยความจำTier 3bPostgreSQLเก็บข้อมูลถาวร
Client (Browser)
      │
      ▼
┌─────────────────────┐
│  Nginx (Load Balancer) │
└──────────┬──────────┘
           │
     ┌─────┼─────┐
     ▼     ▼     ▼
   App1   App2   App3
     │      │      │
     └──────┼──────┘
            │
      ┌─────┴─────┐
      ▼           ▼
    Redis      PostgreSQL
   (Cache)     (Database)
ความแตกต่างระหว่าง Layer กับ Tier ที่เข้าใจได้ชัดขึ้นจาก Lab นี้คือ Layer คือการแยกเชิง Logic ส่วน Tier คือการแยกเชิง Physical จริงๆ

กลยุทธ์การ Cache (Cache-Aside Pattern)
ระบบใช้ Cache-Aside (Lazy Loading) ซึ่งทำงานดังนี้
การอ่านข้อมูล (Read)

เช็คก่อนว่ามีข้อมูลใน Redis หรือเปล่า (key: tasks:all)
ถ้ามี (Cache HIT) → ส่งข้อมูลกลับทันที ไม่ต้องไปถาม Database
ถ้าไม่มี (Cache MISS) → ดึงจาก PostgreSQL แล้วเก็บลง Redis พร้อมตั้ง TTL 60 วินาที

การเขียนข้อมูล (Write)

บันทึกลง PostgreSQL
ลบ Cache (DEL tasks:all) เพื่อให้ Request ครั้งต่อไปดึงข้อมูลใหม่

ประโยชน์ที่เห็นได้ชัดคือ Response Time ลดลงจากประมาณ 50ms เหลือประมาณ 2ms เมื่อข้อมูลอยู่ใน Cache

Load Balancing ด้วย Nginx
Nginx ทำหน้าที่กระจาย Request ไปยัง App Server หลายตัวที่ถูก Scale ด้วย Docker
ตัวอย่าง nginx.conf:
nginxupstream my_app {
    server app:3000;
}

server {
    listen 80;

    location / {
        proxy_pass http://my_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
Docker DNS จะช่วยกระจาย traffic ไปยัง Container ทุกตัวของ service app โดยอัตโนมัติ

วิธีรัน
bash# เริ่มระบบ
docker compose up -d

# Scale App ให้มี 3 Instance
docker compose up -d --scale app=3

# ดู Container ที่กำลังทำงาน
docker compose ps

ผลกระทบต่อ Quality Attributes
คุณสมบัติผลลัพธ์เหตุผลPerformanceดีขึ้นRedis ช่วยลด Response Time ได้อย่างมากScalabilityดีขึ้นเพิ่ม Instance ได้ง่ายด้วยคำสั่ง --scaleAvailabilityดีขึ้นถ้า App Instance หนึ่งพัง ตัวอื่นยังทำงานได้Complexityเพิ่มขึ้นมีหลาย Tier ต้องดูแลมากขึ้น รวมถึงการจัดการ Cache

สิ่งที่ได้เรียนรู้จาก Lab นี้

เข้าใจความแตกต่างระหว่าง Layer (logical) กับ Tier (physical) อย่างชัดเจน
TTL มีความสำคัญมาก ถ้าตั้งนานเกินไปข้อมูลจะ Stale ถ้าสั้นเกินไป Cache ก็ไม่มีประโยชน์
Application ควรเป็น Stateless เพื่อให้ Load Balancer สามารถส่ง Request ไปยัง Server ใดก็ได้
Docker ทำให้การ Scale ระบบง่ายขึ้นมาก เพียงคำสั่งเดียวก็ได้ Instance เพิ่มทันที