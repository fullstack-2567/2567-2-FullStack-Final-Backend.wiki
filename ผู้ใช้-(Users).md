<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ผู้ใช้ (Users)</h1>
<p>Base URL: <code>/api/users</code></p>
<h2>การดึงข้อมูลและการจัดการผู้ใช้</h2>
<p>API สำหรับการดึงข้อมูลและจัดการผู้ใช้ในระบบ ทุก endpoint ต้องการการยืนยันตัวตน (Authentication) ยกเว้นที่ระบุไว้เป็นอย่างอื่น</p>
<h3>ดึงข้อมูลผู้ใช้ทั้งหมด (จำกัดสิทธิ์เฉพาะแอดมิน)</h3>
<pre><code>GET /api/users
</code></pre>
<p><strong>คำอธิบาย:</strong> ดึงรายการผู้ใช้ทั้งหมดในระบบ (จำกัดสิทธิ์เฉพาะแอดมิน)</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer jwt_token
</code></pre>
<p><strong>Query Parameters:</strong></p>
<ul>
<li><code>limit</code> (optional): จำนวนรายการที่ต้องการ (default: 20)</li>
<li><code>offset</code> (optional): จำนวนรายการที่ต้องการข้าม (default: 0)</li>
<li><code>search</code> (optional): คำค้นหาสำหรับ name หรือ email</li>
<li><code>role</code> (optional): กรองตามบทบาท (admin, instructor, student)</li>
</ul>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "total": 100,
    "items": [
      {
        "user_id": "uuid",
        "name": "User Name",
        "email": "user@example.com",
        "sex": "male|female|other",
        "birthdate": "YYYY-MM-DD",
        "created_at": "YYYY-MM-DD HH:MM:SS",
        "roles": ["student"]
      }
    ]
  }
}
</code></pre>
<h3>ดึงข้อมูลผู้ใช้ตาม ID</h3>
<pre><code>GET /api/users/{user_id}
</code></pre>
<p><strong>คำอธิบาย:</strong> ดึงข้อมูลผู้ใช้ตาม ID</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer jwt_token
</code></pre>
<p><strong>Path Parameters:</strong></p>
<ul>
<li><code>user_id</code> (required): รหัสผู้ใช้</li>
</ul>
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
<h3>อัปเดตข้อมูลผู้ใช้</h3>
<pre><code>PATCH /api/users/{user_id}
</code></pre>
<p><strong>คำอธิบาย:</strong> อัปเดตข้อมูลของผู้ใช้ (ผู้ใช้สามารถอัปเดตข้อมูลของตนเอง หรือแอดมินสามารถอัปเดตข้อมูลของผู้ใช้คนอื่น)</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer jwt_token
</code></pre>
<p><strong>Path Parameters:</strong></p>
<ul>
<li><code>user_id</code> (required): รหัสผู้ใช้</li>
</ul>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "name": "Updated Name",
  "sex": "female",
  "birthdate": "1990-01-01"
}
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "user_id": "uuid",
    "name": "Updated Name",
    "email": "user@example.com",
    "sex": "female",
    "birthdate": "1990-01-01",
    "created_at": "YYYY-MM-DD HH:MM:SS",
    "updated_at": "YYYY-MM-DD HH:MM:SS",
    "roles": ["student"]
  }
}
</code></pre>
<h3>ดึงความคืบหน้าการเรียนของผู้ใช้</h3>
<pre><code>GET /api/users/{user_id}/progress
</code></pre>
<p><strong>คำอธิบาย:</strong> ดึงข้อมูลความคืบหน้าการเรียนทั้งหมดของผู้ใช้</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer jwt_token
</code></pre>
<p><strong>Path Parameters:</strong></p>
<ul>
<li><code>user_id</code> (required): รหัสผู้ใช้</li>
</ul>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "total_contents": 10,
    "completed_contents": 3,
    "in_progress_contents": 7,
    "average_progress": 45.7,
    "items": [
      {
        "content_id": "uuid",
        "content_name": "Course Title",
        "progress_percentage": 75,
        "current_position": 450,
        "last_accessed": "YYYY-MM-DD HH:MM:SS",
        "completed": false
      }
    ]
  }
}
</code></pre>
<h3>ดึงโปรเจกต์ของผู้ใช้</h3>
<pre><code>GET /api/users/{user_id}/projects
</code></pre>
<p><strong>คำอธิบาย:</strong> ดึงรายการโปรเจกต์ทั้งหมดของผู้ใช้</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer jwt_token
</code></pre>
<p><strong>Path Parameters:</strong></p>
<ul>
<li><code>user_id</code> (required): รหัสผู้ใช้</li>
</ul>
<p><strong>Query Parameters:</strong></p>
<ul>
<li><code>status</code> (optional): กรองตามสถานะโปรเจกต์ (submitted, review1, review2, review3, completed)</li>
</ul>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "total": 5,
    "items": [
      {
        "project_id": "uuid",
        "project_name": "Project Title",
        "file_url": "https://s3-bucket-url/projects/project_file.pdf",
        "submitted_at": "YYYY-MM-DD HH:MM:SS",
        "status": "submitted|review1|review2|review3|completed"
      }
    ]
  }
}
</code></pre>
<h3>ดึงเนื้อหาที่ลงทะเบียนของผู้ใช้</h3>
<pre><code>GET /api/users/{user_id}/contents
</code></pre>
<p><strong>คำอธิบาย:</strong> ดึงรายการเนื้อหาทั้งหมดที่ผู้ใช้ลงทะเบียน</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer jwt_token
</code></pre>
<p><strong>Path Parameters:</strong></p>
<ul>
<li><code>user_id</code> (required): รหัสผู้ใช้</li>
</ul>
<p><strong>Query Parameters:</strong></p>
<ul>
<li><code>status</code> (optional): กรองตามสถานะ (enrolled, completed)</li>
</ul>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "total": 8,
    "items": [
      {
        "content_id": "uuid",
        "content_name": "Course Title",
        "content_description": "Short description",
        "content_thumbnail": "https://s3-bucket-url/thumbnail.jpg",
        "enrolled_at": "YYYY-MM-DD HH:MM:SS",
        "completed_at": "YYYY-MM-DD HH:MM:SS",
        "progress_percentage": 75
      }
    ]
  }
}
</code></pre>
<h3>เปลี่ยนสถานะผู้ใช้ (สำหรับแอดมิน)</h3>
<pre><code>PATCH /api/users/{user_id}/status
</code></pre>
<p><strong>คำอธิบาย:</strong> เปิดหรือปิดการใช้งานบัญชีผู้ใช้ (จำกัดสิทธิ์เฉพาะแอดมิน)</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer jwt_token
</code></pre>
<p><strong>Path Parameters:</strong></p>
<ul>
<li><code>user_id</code> (required): รหัสผู้ใช้</li>
</ul>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "active": true|false
}
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "user_id": "uuid",
    "name": "User Name",
    "email": "user@example.com",
    "active": true|false,
    "updated_at": "YYYY-MM-DD HH:MM:SS"
  }
}
</code></pre>
<h3>ดึงข้อมูลไฟล์ที่อัปโหลดของผู้ใช้</h3>
<pre><code>GET /api/users/{user_id}/files
</code></pre>
<p><strong>คำอธิบาย:</strong> ดึงรายการไฟล์ทั้งหมดที่ผู้ใช้อัปโหลด</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer jwt_token
</code></pre>
<p><strong>Path Parameters:</strong></p>
<ul>
<li><code>user_id</code> (required): รหัสผู้ใช้</li>
</ul>
<p><strong>Query Parameters:</strong></p>
<ul>
<li><code>type</code> (optional): กรองตามประเภทไฟล์ (video, image, document)</li>
</ul>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "status": "success",
  "data": {
    "total": 15,
    "items": [
      {
        "file_id": "uuid",
        "file_name": "document_file_name.pdf",
        "file_url": "https://s3-bucket-url/documents/document_file_name.pdf",
        "file_size": 5000000,
        "file_type": "document",
        "created_at": "YYYY-MM-DD HH:MM:SS"
      }
    ]
  }
}
</code></pre>
<h2>รหัสข้อผิดพลาด (Users Error Codes)</h2>

รหัสข้อผิดพลาด | HTTP Status | คำอธิบาย
-- | -- | --
USER_NOT_FOUND | 404 | ไม่พบผู้ใช้ที่มี ID ที่ระบุ
USER_UPDATE_FAILED | 400 | ไม่สามารถอัปเดตข้อมูลผู้ใช้ได้
USER_ACCESS_DENIED | 403 | ไม่มีสิทธิ์เข้าถึงข้อมูลผู้ใช้นี้
USER_DATA_INVALID | 422 | ข้อมูลผู้ใช้ไม่ถูกต้อง
USER_STATUS_CHANGE_FAILED | 400 | ไม่สามารถเปลี่ยนสถานะผู้ใช้ได้


<h2>ความปลอดภัย</h2>
<ol>
<li>ผู้ใช้ที่ไม่ใช่แอดมินสามารถดูและแก้ไขได้เฉพาะข้อมูลของตนเองเท่านั้น</li>
<li>แอดมินสามารถดูและแก้ไขข้อมูลของผู้ใช้ทุกคนได้</li>
<li>การอัปเดตอีเมลอาจต้องมีการยืนยันอีเมลใหม่</li>
<li>ข้อมูลวันเกิดและเพศถือเป็นข้อมูลส่วนบุคคลที่ต้องได้รับการปกป้อง</li>
<li>ทุก API ต้องยืนยันตัวตนด้วย JWT token</li>
</ol></body></html><!--EndFragment-->
</body>
</html>