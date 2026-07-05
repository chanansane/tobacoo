# 🌿 Tobacco Disease Detection AI

โปรเจคปัญญาประดิษฐ์สำหรับตรวจจับและวินิจฉัยโรคใบยาสูบผ่านภาพถ่าย โดยรองรับการทำนาย 4 คลาส ได้แก่ โรคใบจุด, ใบปกติ, ไวรัสโมสาก และ โรคใบเหี่ยว 

## 📖 1. คำอธิบายโปรเจค (Project Description)
ระบบนี้ถูกออกแบบมาเพื่อให้เกษตรกรสามารถถ่ายรูปใบยาสูบผ่านแอปพลิเคชัน/เว็บแอปพลิเคชัน เพื่อนำไปประมวลผลด้วยโมเดล AI (TensorFlow/Keras) ระบบจะส่งผลการทำนายเปอร์เซ็นต์ความมั่นใจ พร้อมคำแนะนำเบื้องต้นกลับมายังหน้าจอ นอกจากนี้ยังมีการเก็บประวัติการสแกนลงฐานข้อมูล (Supabase) เพื่อให้ผู้ใช้และแอดมินสามารถดูย้อนหลังได้

### ระบบทำงานอย่างไร?
1. **ผู้ใช้ถ่ายรูปหรืออัปโหลดรูปภาพ** ใบยาสูบผ่านหน้าเว็บ (Frontend - HTML/JS)
2. **ส่งรูปภาพไปวิเคราะห์** ระบบจะส่ง API Request ไปที่เซิร์ฟเวอร์ AI (FastAPI - Python) ที่รันโมเดล `final_model.keras`
3. **การประมวลผลและส่งผลลัพธ์** โมเดลจะจำแนกภาพและส่งผลลัพธ์กลับมาพร้อมเปอร์เซ็นต์ความน่าจะเป็น
4. **แสดงผลและบันทึกข้อมูล** หากความมั่นใจสูงกว่า 80% ระบบจะแสดงคำแนะนำและอัปโหลดรูปภาพพร้อมผลลัพธ์ลงบนฐานข้อมูลและ Storage (Supabase)

### วิธีติดตั้งและรันโปรเจค

**การเตรียมความพร้อม**
โปรเจคนี้ประกอบด้วยสองเซิร์ฟเวอร์ที่ต้องรันพร้อมกัน (Node.js และ Python FastAPI)

1. **ติดตั้ง Node.js** (สำหรับ Frontend / Web Server)
   ```bash
   npm install
   ```
2. **ติดตั้ง Python Requirements** (สำหรับ AI Server)
   ```bash
   cd model
   pip install -r requirements.txt
   ```

**การรันเซิร์ฟเวอร์**
- **Terminal 1: รัน Frontend / Web Server (Node.js)**
  ```bash
  node server.js
  # หรือใช้ npx serve public เพื่อจำลอง static server
  ```
- **Terminal 2: รัน AI Server (Python/FastAPI)**
  ```bash
  cd model
  uvicorn app:app --reload
  ```

### ตัวอย่างการใช้งานเบื้องต้น
1. เปิดเว็บเบราว์เซอร์ไปที่ `http://localhost:3000`
2. สมัครสมาชิก / เข้าสู่ระบบ
3. ไปที่เมนู **สแกนโรค (Scan)**
4. เลือกรูปภาพใบยาสูบจากอุปกรณ์ของคุณ
5. รอ AI วิเคราะห์ผลลัพธ์ ระบบจะแสดงผลการวินิจฉัยพร้อมคำแนะนำในการดูแล

---

## 🏗 2. Architecture Document (สถาปัตยกรรมระบบ)

### ภาพรวมสถาปัตยกรรมระบบ (Architecture Diagram)

```mermaid
graph TD
    Client[Client Browser / Mobile]
    NodeServer[Node.js Web Server]
    FastAPI[Python FastAPI / AI Engine]
    SupabaseDB[(Supabase PostgreSQL)]
    SupabaseStorage[(Supabase Storage)]
    
    Client -->|1. Request UI| NodeServer
    NodeServer -->|2. Serve HTML/JS/CSS| Client
    Client -->|3. Upload Image| FastAPI
    FastAPI -->|4. Predict using Keras| FastAPI
    FastAPI -->|5. Return Disease & %| Client
    Client -->|6. Save Data (if > 80%)| SupabaseDB
    Client -->|7. Upload Image| SupabaseStorage
```

### เทคโนโลยีที่ใช้และเหตุผลที่เลือก
1. **Frontend**: HTML5, Vanilla JavaScript, CSS3
   - *เหตุผล*: เบา โหลดเร็ว ไม่ซับซ้อน เหมาะกับการพัฒนาต้นแบบที่รวดเร็ว
2. **Web Server**: Node.js + Express
   - *เหตุผล*: สำหรับเสิร์ฟไฟล์ Static (หน้าเว็บ) ให้กับผู้ใช้งานแบบง่าย ๆ
3. **AI Backend Service**: Python + FastAPI
   - *เหตุผล*: FastAPI มีประสิทธิภาพสูง รองรับ Asynchronous และทำงานร่วมกับ TensorFlow/Keras ได้อย่างไร้รอยต่อในระบบนิเวศของ Python
4. **Database & Storage**: Supabase (BaaS)
   - *เหตุผล*: จัดการ Auth, Database และ Storage ได้ครบจบในที่เดียว รองรับการเขียนจาก Client (Frontend) ได้โดยตรงผ่าน Row Level Security (RLS)
5. **AI Model**: TensorFlow / Keras
   - *เหตุผล*: เทคโนโลยีมาตรฐานสำหรับการสร้างโมเดล Image Classification (Computer Vision)

### โครงสร้าง Folder และ Module (Folder Structure)

```
d:\Tobacco
├── README.md               # เอกสารหลัก
├── package.json            # ไฟล์จัดการ Dependencies ของ Node.js
├── server.js               # Web Server ของ Node.js (Mock API)
├── public/                 # แหล่งรวมโค้ด Frontend (HTML/JS/CSS)
│   ├── index.html          # หน้า Home
│   ├── script.js           # โลจิกหลักของ Frontend (การสแกน, ประวัติ)
│   ├── auth.js             # โลจิกสำหรับการ Login/Register 
│   └── style.css           # สไตล์ของหน้าเว็บทั้งหมด
└── model/                  # โฟลเดอร์สำหรับบริการ AI (Backend)
    ├── app.py              # โค้ด FastAPI สำหรับรันโมเดลและรับรูป
    ├── final_model.keras   # โมเดลที่ถูกเทรนและบันทึกไว้
    └── requirements.txt    # ไฟล์ไลบรารีของ Python
```

---

## 🔌 3. API Documentation

### 3.1 AI Prediction API (FastAPI)
API สำหรับรับรูปภาพและคืนค่าเป็นผลการทำนายโรคใบยาสูบ

*   **URL:** `/predict`
*   **Method:** `POST`
*   **Base URL:** `http://localhost:8000` (หรือ URL บน Production)
*   **Content-Type:** `multipart/form-data`

**Request Parameters:**
| Parameter | Type   | Description                |
| :-------- | :----- | :------------------------- |
| `file`    | File   | รูปภาพใบยาสูบที่ต้องการตรวจสอบ |

**Success Response Format (200 OK):**
```json
{
  "disease": "โรคใบจุด",
  "confidence": 97.55,
  "all_confidences": {
    "โรคใบจุด": 97.55,
    "ใบปกติ": 1.20,
    "ไวรัสโมสาก": 0.15,
    "โรคใบเหี่ยว": 1.10
  }
}
```

**Error Responses:**
*   **400 Bad Request**: "กรุณาอัปโหลดไฟล์รูปภาพเท่านั้น"
*   **400 Bad Request**: "ไม่สามารถอ่านไฟล์รูปภาพได้"

### 3.2 Mock Upload API (Node.js) - *อยู่ระหว่างการพัฒนา/ไม่ได้ใช้จริง*
API ตัวนี้อยู่ใน `server.js` ซึ่งปัจจุบันส่งค่าการทำนายจำลองกลับมา

*   **URL:** `/upload`
*   **Method:** `POST`
*   **Base URL:** `http://localhost:3000`
*   **Content-Type:** `multipart/form-data`

### 3.3 Supabase Integration (Client-Side DB Calls)
ระบบ Frontend มีการติดต่อโดยตรงกับ Supabase REST API ผ่าน Client SDK (`@supabase/supabase-js`)
การเรียกใช้งานมีดังนี้:
*   `supabase.auth.signUp()` / `signInWithPassword()`: สำหรับการยืนยันตัวตน
*   `supabase.from('users').insert()`: เก็บข้อมูลสิทธิ์ User
*   `supabase.storage.from('history_images').upload()`: เก็บไฟล์ภาพ
*   `supabase.from('scans').insert()`: บันทึกประวัติการสแกนลง Database

---

## 🗄 4. Database Schema (Supabase)

### ER Diagram (Entity Relationship Diagram)

```mermaid
erDiagram
    USERS ||--o{ SCANS : "has many"
    USERS ||--o{ ADMIN_SCANS : "has many"

    USERS {
        uuid id PK "auth.users ID"
        string email
        string role "user หรือ admin"
    }

    SCANS {
        bigint id PK
        uuid user_id FK
        string disease
        string confidence
        string image_url
        timestamp created_at
    }

    ADMIN_SCANS {
        bigint id PK
        uuid user_id FK
        string disease
        string confidence
        string admin_image_url
        timestamp created_at
    }
```

### คำอธิบายตาราง (Table Descriptions)
1. **`users`**: เก็บข้อมูลเบื้องต้นและระดับสิทธิ์การเข้าถึงของผู้ใช้งานแต่ละราย (Primary Key คือ `id` จากระบบ Auth, `role` คือ 'user' หรือ 'admin')
2. **`scans`**: เก็บประวัติการสแกนและผลการวินิจฉัยของผู้ใช้ทั่วไป เพื่อแสดงในหน้าประวัติ
3. **`admin_scans`**: เก็บประวัติการสแกนที่ถูกแยกออกมาเพื่อให้ผู้ดูแลระบบตรวจสอบ

### ข้อมูลเกี่ยวกับ Indexes และ Storage
*   ควรมีการทำ Index บนคอลัมน์ `user_id` ในตาราง `scans` และ `admin_scans`
*   **Storage Buckets**: 
    - `history_images`: อัปโหลดภาพสำหรับการดูย้อนหลังโดยผู้ใช้
    - `history_admin_images`: โคลนภาพไปเก็บอีกโฟลเดอร์สำหรับแอดมิน

---

## 🛠 5. Setup & Configuration Guide

### Environment Variables ที่ต้องตั้งค่า
- **ฝั่ง Client (Frontend)**: ปัจจุบันคีย์ถูกฝังไว้ในไฟล์ `public/auth.js` แนะนำให้แยกออกมาตั้งค่าหรือใช้ `.env.local` เพื่อความปลอดภัย
  *   `SUPABASE_URL`: ลิงก์โปรเจค Supabase ของคุณ
  *   `SUPABASE_KEY`: Anon / Public API Key
- **ฝั่ง Server (Node.js)**: สร้างไฟล์ `.env` ใน Root Directory สำหรับตัวแปรเช่น `PORT=3000`

### ขั้นตอน Deployment เบื้องต้น
1. **Deploy Frontend (HTML/JS/CSS):** สามารถโฮสต์บน Vercel, Netlify หรือ GitHub Pages ได้ทันทีโดยเลือกเป้าหมายไปที่โฟลเดอร์ `public/`
2. **Deploy AI Server (Python):** ใช้แพลตฟอร์มอย่าง Render หรือ Railway ตั้งค่า Build Command: `pip install -r requirements.txt` และ Start Command: `uvicorn app:app --host 0.0.0.0 --port $PORT`
3. **อัปเดต API URLs บน Production:** เมื่อ Deploy Python สำเร็จ นำ URL ไปอัปเดตแทนที่ `http://localhost:8000/predict` ใน `public/script.js`

---

## 🧑‍💻 6. Code Comments & Standards

### Coding Conventions ที่ใช้
*   **JavaScript (Frontend / Node.js)**: 
    - ใช้ **CamelCase** สำหรับตัวแปรและฟังก์ชัน
    - นิยมใช้ `async / await` และจัดการ Error ด้วย `try...catch`
    - ใช้ Backticks (`` ` ``) สำหรับการจัดการ Template Literals และ HTML Injection
*   **Python (FastAPI)**: 
    - ใช้ **Snake_Case** สำหรับชื่อตัวแปรและฟังก์ชัน
    - ใส่ Type Hinting เพื่อความชัดเจน (เช่น `file: UploadFile`)
    - ใช้ตัวพิมพ์ใหญ่ล้วนกับค่าคงที่ (เช่น `CLASS_NAMES`)

### Best Practices สำหรับโปรเจคนี้
1. **การจัดการข้อผิดพลาด (Error Handling):** แจ้งเตือนผู้ใช้ด้วยข้อความที่เข้าใจง่าย หากเซิร์ฟเวอร์ AI ล่มหรือ API ทำงานผิดพลาด
2. **Security:** ควรซ่อน `SUPABASE_URL` และ `SUPABASE_KEY` บน Frontend หรือเปลี่ยนไปใช้ระบบเรียกผ่าน Proxy แทน
3. **Model Versioning:** หากโมเดล `.keras` ถูกอัปเดต ควรเก็บแยกเวอร์ชัน เพื่อความง่ายในการย้อนกลับ (Rollback) กรณีที่โมเดลใหม่มีปัญหา

---

## 🔮 7. Known Issues & Future Plans

### Known Issues (ปัญหา/ข้อจำกัดที่พบแล้ว)
1. **Supabase Keys บน Frontend:** ฝัง API Key ในไฟล์ JS เสี่ยงต่อการถูกเข้าถึงหากตั้ง RLS ไว้ไม่ดี
2. **การทำซ้ำไฟล์รูปภาพ:** ไฟล์รูปถูกอัปโหลดซ้ำสองครั้ง (`history_images` และ `history_admin_images`) เปลืองพื้นที่จัดเก็บ
3. **Backend Node.js เป็น Mock:** `/upload` ใน `server.js` เป็นเพียง Mock ข้อมูล ไม่ได้ยิงไปยังโมเดล
4. **Error ใน Layer จาก Keras:** `app.py` ต้องใส่โค้ด Patch `quantization_config` เพื่อแก้ปัญหาระหว่างโหลดโมเดล

### Future Plans (แผนการพัฒนาในอนาคต)
1. **Architecture Refactoring:** ย้ายโค้ดติดต่อไปยัง Supabase ให้ทำงานที่ฝั่ง Node.js Server แทน เพื่อป้องกัน API Key หลุดจากหน้าบ้าน
2. **Backend Consolidation:** ให้ Frontend ยิง API ไปที่ Node.js เป็นศูนย์กลาง และ Node.js จึงยิงไปที่ FastAPI (Python) อีกทอดหนึ่ง
3. **UI / UX Improvements:** เปลี่ยนจาก Alert ธรรมดาเป็น Notification Modal แจ้งผลการอัปโหลดที่สวยงามขึ้น
4. **Admin Dashboard:** ปรับปรุงหน้าแอดมิน เพื่อให้สามารถจัดการผู้ใช้ หรือลบสถิติ/รูปที่ขยะได้สะดวก

---

## 💻 8. เครื่องมือและเทคโนโลยีที่ใช้ (Tools & Technologies)

*   **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
*   **Backend & API:** Node.js (Express), Python (FastAPI)
*   **AI & Machine Learning:** TensorFlow, Keras
*   **Database & Storage:** Supabase (PostgreSQL, Storage)
*   **Version Control & Deployment:** Git, Render / Railway (แนะนำ)
