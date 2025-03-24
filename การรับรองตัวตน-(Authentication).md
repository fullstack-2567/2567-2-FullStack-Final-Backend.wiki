<html>
<body>
<!--StartFragment--><html><head></head><body><h2>การรับรองตัวตน (Authentication)</h2>
<p>Base URL: <code>/api/auth</code></p>
<p>ระบบรับรองตัวตนใช้ Google OAuth เป็นวิธีหลักในการล็อกอิน และใช้ JWT (JSON Web Token) สำหรับการรักษาสถานะการเข้าสู่ระบบ</p>
<h3>Google Authentication</h3>
<pre><code>POST /api/auth/google
</code></pre>
<p><strong>คำอธิบาย:</strong> รับรองตัวตนผู้ใช้ด้วย Google OAuth</p>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "token": "google_auth_token"
}
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "user_id": "uuid",
    "name": "User Name",
    "email": "user@example.com",
    "sex": "male|female|other",
    "birthdate": "YYYY-MM-DD",
    "created_at": "YYYY-MM-DD HH:MM:SS",
    "access_token": "jwt_token",
    "refresh_token": "refresh_token",
    "expires_in": 3600
  }
}
</code></pre>
<h3>Refresh Token</h3>
<pre><code>POST /api/auth/refresh
</code></pre>
<p><strong>คำอธิบาย:</strong> ขอ access token ใหม่เมื่อ token เดิมหมดอายุ</p>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "refresh_token": "refresh_token_string"
}
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "access_token": "new_jwt_token",
    "refresh_token": "new_refresh_token",
    "expires_in": 3600
  }
}
</code></pre>
<h3>Logout</h3>
<pre><code>POST /api/auth/logout
</code></pre>
<p><strong>คำอธิบาย:</strong> ยกเลิกการใช้งาน token และออกจากระบบ</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer jwt_token
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "message": "Successfully logged out"
  }
}
</code></pre>
<h3>Verify Token</h3>
<pre><code>POST /api/auth/verify
</code></pre>
<p><strong>คำอธิบาย:</strong> ตรวจสอบความถูกต้องของ token</p>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "access_token": "jwt_token"
}
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "valid": true,
    "user_id": "uuid",
    "expires_in": 2400
  }
}
</code></pre>
<h3>Get Current User</h3>
<pre><code>GET /api/auth/me
</code></pre>
<p><strong>คำอธิบาย:</strong> ดึงข้อมูลผู้ใช้ปัจจุบันจาก token</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer jwt_token
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "user_id": "uuid",
    "name": "User Name",
    "email": "user@example.com",
    "sex": "male|female|other",
    "birthdate": "YYYY-MM-DD",
    "created_at": "YYYY-MM-DD HH:MM:SS",
    "roles": ["student"]
  }
}
</code></pre>
<h3>รหัสข้อผิดพลาด (Authentication Error Codes)</h3>

รหัสข้อผิดพลาด | HTTP Status | คำอธิบาย
-- | -- | --
AUTH_GOOGLE_FAILED | 400 | กระบวนการยืนยันตัวตนด้วย Google ล้มเหลว
AUTH_INVALID_TOKEN | 401 | โทเค็นการยืนยันตัวตนไม่ถูกต้อง
AUTH_TOKEN_EXPIRED | 401 | โทเค็นการยืนยันตัวตนหมดอายุ
AUTH_REFRESH_INVALID | 401 | Refresh token ไม่ถูกต้อง
AUTH_REFRESH_EXPIRED | 401 | Refresh token หมดอายุ
AUTH_USER_NOT_FOUND | 404 | ไม่พบบัญชีผู้ใช้
AUTH_USER_DISABLED | 403 | บัญชีผู้ใช้ถูกปิดการใช้งาน


<h3>ตัวอย่างการใช้งาน</h3>
<h4>ขั้นตอนการรับรองตัวตนและใช้งาน API:</h4>
<ol>
<li>ร้องขอการรับรองตัวตนผ่าน Google OAuth ด้วย <code>POST /api/auth/google</code></li>
<li>บันทึก <code>access_token</code> และ <code>refresh_token</code> ที่ได้รับ</li>
<li>ใช้ <code>access_token</code> ในการเรียกใช้ API อื่นๆ โดยแนบใน header <code>Authorization: Bearer &lt;access_token&gt;</code></li>
<li>เมื่อ <code>access_token</code> หมดอายุ ให้ขอ token ใหม่ด้วย <code>POST /api/auth/refresh</code></li>
<li>เมื่อต้องการออกจากระบบ ให้เรียกใช้ <code>POST /api/auth/logout</code></li>
</ol>
<h4>Security Best Practices:</h4>
<ul>
<li><code>access_token</code> มีอายุการใช้งานจำกัด (1 ชั่วโมง)</li>
<li><code>refresh_token</code> มีอายุการใช้งานนานกว่า (30 วัน) และสามารถใช้ได้เพียงครั้งเดียว</li>
<li>ทุกครั้งที่ใช้ <code>refresh_token</code> จะได้รับ token ชุดใหม่ทั้ง <code>access_token</code> และ <code>refresh_token</code></li>
<li>ข้อมูลที่ต้องการการรับรองตัวตนจะต้องส่ง <code>access_token</code> ใน header ทุกครั้ง</li>
</ul></body></html><!--EndFragment-->
</body>
</html>