- JwtAuthGuard	ตรวจว่า request มี JWT ถูกต้อง
- RolesGuard	ตรวจว่า user มี role ตรงตามที่ route ต้องการ
- @Roles(...)	ระบุว่า route นี้ต้องการ role ไหนบ้าง
- @Public()	ทำให้ route นี้ไม่ต้อง login


✅ เปิด route ให้ทุกคน (แม้ไม่ login)
```ts
@Public()
@Get('public')
getPublicData() {
  return { message: 'เปิดให้ทุกคนเข้าได้' };
}
```
🔐 เปิดให้เฉพาะคนที่ login (มี token)
```ts
@Get('profile')
getProfile(@Req() req) {
  return req.user; // มีเฉพาะคนที่ login
}
```
👮‍♂️ เปิดเฉพาะ role ที่กำหนด
```ts
@Roles(UserRole.ADMIN)
@Get('admin-only')
getAdminData() {
  return { message: 'เฉพาะแอดมินเข้าได้' };
}
```
👥 เปิดให้หลาย role เข้าได้
```ts
@Roles(UserRole.ADMIN, UserRole.MODERATOR)
@Get('mod-or-admin')
getSpecialData() {
  return { message: 'แอดมินหรือม็อดเข้าได้' };
}
```