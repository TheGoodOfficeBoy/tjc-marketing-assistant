# TJC Marketing Assistant

เว็บ Portal ศูนย์รวมเครื่องมือและระบบงานสำหรับ **ทีมประมูล บริษัท ทีเจซี คอร์ปอเรชั่น จำกัด** (Deploy บน GitHub Pages)

- **หน้าเว็บหลัก (Dashboard)**: https://thegoodofficeboy.github.io/tjc-marketing-assistant/app.html
- **หน้าเข้าสู่ระบบ (Login)**: https://thegoodofficeboy.github.io/tjc-marketing-assistant/
- **ทำเนียบทีมงาน**: https://thegoodofficeboy.github.io/tjc-marketing-assistant/team-members.html

---

## โครงสร้างโฟลเดอร์ (Repository Structure)

```text
tjc-marketing-assistant/
├── README.md                  # คู่มือภาพรวมโปรเจกต์และการใช้งาน
├── AGENTS.md                  # คู่มือโครงสร้างและกฎการทำงานสำหรับ AI Agent
│
├── index.html                 # หน้าเข้าสู่ระบบ / สมัครสมาชิก (GitHub Pages Root)
├── app.html                   # หน้าหลัก Portal (GP Pro e-bidding + Assistant + Tools)
├── profile.html               # หน้าข้อมูลโปรไฟล์และสิทธิ์ผู้ใช้งาน
├── admin.html                 # หน้า Admin Panel สำหรับจัดการสิทธิ์ผู้ใช้
├── team-members.html          # หน้าทำเนียบสมาชิกทีมประมูลและข้อมูลบริษัท/สาขา
│
├── pages/                     # หน้าเว็บย่อย / เครื่องมือเสริมแยกเดี่ยว
│   ├── Ot-portal-page.html    # ระบบ OT Management Portal
│   └── QT_EKC.html            # ฟอร์มใบเสนอราคา (QT EKC)
│
├── assets/                    # ไฟล์ Static Assets แยกตามประเภท
│   ├── css/
│   │   └── styles.css         # สไตล์กลาง รองรับ Cyber Dark & Lab Light
│   ├── js/
│   │   ├── firebase.js        # ตั้งค่า Firebase Auth / Firestore / Realtime DB
│   │   ├── login.js           # ระบบ Login / Register (ใช้ใน index.html)
│   │   ├── profile.js         # ระบบแสดงข้อมูลโปรไฟล์ (ใช้ใน profile.html)
│   │   ├── admin.js           # ระบบจัดการ Role (ใช้ใน admin.html)
│   │   ├── app-page.js        # สคริปต์ Session/Auth สำหรับหน้า Portal
│   │   └── app.js             # สคริปต์ Auth/Portal เสริม
│   └── images/
│       ├── logos/             # โลโก้บริษัทและไอคอนระบบ (TJC, iHatePDF ฯลฯ)
│       └── team/              # รูปโปรไฟล์สมาชิกทีมประมูล (ใช้ใน team-members.html)
│
└── archive/                   # ไฟล์สำรองและเวอร์ชันเก่า (เก็บไว้อ้างอิง ไม่ใช้บนหน้าเว็บหลัก)
    ├── app-v.0.0.1.html
    ├── backup-app.html
    ├── back-up-conextra.html
    ├── back-up-petcol.html
    ├── back-up-ttd.html
    ├── back-up-TJC-FIGHTER.html
    └── game.js
```

---

## จุดสังเกตสำคัญในการแก้ไขไฟล์

1. **หน้าหลัก 5 ไฟล์ที่อยู่ที่ Root** (`index.html`, `app.html`, `profile.html`, `admin.html`, `team-members.html`) คงไว้ที่ Root เพื่อรักษา URL เดิมบน GitHub Pages ไม่ให้ลิงก์ที่ทีมบันทึกไว้เสีย
2. **เพิ่มรูปภาพใหม่**:
   - โลโก้/ไอคอน → วางใน `assets/images/logos/`
   - รูปสมาชิกทีม → วางใน `assets/images/team/`
3. **เพิ่มหน้าเครื่องมือใหม่**: วางใน `pages/` (หรือที่ Root เฉพาะกรณีต้องการ URL สั้นแบบหน้าหลัก)
4. **ไฟล์สำรอง (Backup)**: เก็บใน `archive/` เท่านั้น เพื่อไม่ให้ปะปนกับไฟล์ที่ใช้งานจริง

---

## การทดสอบบนเครื่อง (Local Preview)

รัน static server ที่โฟลเดอร์ root ของโปรเจกต์ เช่น:

```bash
python -m http.server 8765
```

จากนั้นเปิดเบราว์เซอร์ไปที่ `http://127.0.0.1:8765/app.html`
