# การรับรองตัวตน (Authentication

ระบบรับรองตัวตนนี้ใช้ **Google OAuth 2.0** สำหรับการเข้าสู่ระบบ และ **JWT (JSON Web Token)** สำหรับการรักษาสถานะการเข้าสู่ระบบในการใช้งาน API

### การทำงานของ Google OAuth

1. **Client-side Flow**:
   - ผู้ใช้คลิกปุ่ม "Sign in with Google" ในแอปพลิเคชัน
   - Google แสดงหน้าต่างให้ผู้ใช้ล็อกอินและให้สิทธิ์แอปในการเข้าถึงข้อมูล
   - หลังจากผู้ใช้ยอมรับ Google จะส่ง `google_auth_token` (ID token) กลับไปยังแอปพลิเคชัน
   - แอปพลิเคชันส่ง `google_auth_token` นี้ไปยัง API ที่ `/api/auth/google`

2. **Server-side Verification**:
   - เซิร์ฟเวอร์จะตรวจสอบความถูกต้องของ `google_auth_token` กับ Google API
   - ดึงข้อมูลผู้ใช้จากโทเค็น (email, name, ฯลฯ)
   - ตรวจสอบว่าผู้ใช้มีในระบบหรือไม่ หากไม่มีให้สร้างผู้ใช้ใหม่
   - สร้าง JWT token (access_token และ refresh_token) และส่งกลับไปให้ผู้ใช้

### การทำงานของ JWT (JSON Web Token)

1. **Access Token**:
   - เป็นโทเค็นที่ใช้เพื่อยืนยันตัวตนในการเรียกใช้ API
   - มีอายุการใช้งานสั้น (ในตัวอย่างคือ 3600 วินาที หรือ 1 ชั่วโมง)
   - ประกอบด้วย 3 ส่วน: Header, Payload (ข้อมูลผู้ใช้), และ Signature
   - ต้องส่งในทุกคำขอที่ต้องการการยืนยันตัวตนผ่าน Header: `Authorization: Bearer <access_token>`

2. **Refresh Token**:
   - ใช้เพื่อขอ access_token ใหม่เมื่อ token เดิมหมดอายุ
   - มีอายุการใช้งานยาวกว่า (เช่น 30 วัน)
   - มีความปลอดภัยสูงกว่าเพราะใช้เฉพาะกับ endpoint `/api/auth/refresh` เท่านั้น
   - ควรเก็บไว้อย่างปลอดภัยที่ฝั่ง client

## API WorkFlow

1. **การเข้าสู่ระบบ** (`POST /api/auth/google`):
   ```
   Client App -> Google Login -> ได้รับ google_auth_token -> ส่งไปยัง API ของคุณ -> ได้รับ JWT tokens
   ```

2. **การใช้งาน API** ที่ต้องการการยืนยันตัวตน:
   ```
   ส่งคำขอพร้อม Header: Authorization: Bearer <access_token>
   ```

3. **เมื่อ Access Token หมดอายุ** (`POST /api/auth/refresh`):
   ```
   ส่ง refresh_token -> ได้รับ access_token และ refresh_token ใหม่
   ```

4. **การตรวจสอบสถานะโทเค็น** (`POST /api/auth/verify`):
   ```
   ส่ง access_token -> ตรวจสอบว่ายังใช้งานได้หรือไม่
   ```

5. **การดึงข้อมูลผู้ใช้ปัจจุบัน** (`GET /api/auth/me`):
   ```
   ส่งคำขอพร้อม Header: Authorization: Bearer <access_token> -> ได้รับข้อมูลผู้ใช้
   ```

6. **การออกจากระบบ** (`POST /api/auth/logout`):
   ```
   ส่งคำขอพร้อม Header: Authorization: Bearer <access_token> -> ระบบจะทำให้ refresh_token เป็นโมฆะ
   ```

## การจัดการกับโทเค็นฝั่ง Client

1. **เก็บ Tokens**:
   - `access_token` - สามารถเก็บใน memory หรือ localStorage
   - `refresh_token` - ควรเก็บอย่างปลอดภัย เช่น HttpOnly Cookie

2. **การจัดการหมดอายุ**:
   - ติดตาม `expires_in` เพื่อทราบเวลาหมดอายุของ access_token
   - เรียกใช้ refresh token ก่อน access_token หมดอายุเพื่อให้ผู้ใช้ยังคงใช้งานได้ต่อเนื่อง
   - หากทั้ง tokens หมดอายุ ต้องให้ผู้ใช้ล็อกอินใหม่

3. **การจัดการข้อผิดพลาด**:
   - หากได้รับ `AUTH_TOKEN_EXPIRED` (401) - ลองใช้ refresh token
   - หากได้รับ `AUTH_REFRESH_EXPIRED` (401) - ให้ผู้ใช้ล็อกอินใหม่
   - หากได้รับ `AUTH_USER_DISABLED` (403) - แจ้งผู้ใช้ว่าบัญชีถูกปิดการใช้งาน

## การรักษาความปลอดภัย

1. **ทุกการสื่อสารควรใช้ HTTPS** เพื่อป้องกันการดักจับข้อมูล
2. **ตั้งค่า Expiration Time ที่เหมาะสม**:
   - access_token: 15-60 นาที
   - refresh_token: 1-30 วัน
3. **Invalidate Tokens** เมื่อ:
   - ผู้ใช้เปลี่ยนรหัสผ่าน
   - ตรวจพบกิจกรรมที่น่าสงสัย
   - ผู้ใช้ล็อกเอาท์
4. **ไม่ควรเก็บข้อมูลสำคัญใน JWT Payload** เนื่องจากสามารถถอดรหัสได้ง่าย
5. **CORS (Cross-Origin Resource Sharing)** ตั้งค่าอย่างเหมาะสมเพื่อป้องกันการเข้าถึงจากโดเมนที่ไม่ได้รับอนุญาต