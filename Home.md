**SL Auto FB**

* Envelopment
  * [.NET Core 3.1](https://dotnet.microsoft.com/download/dotnet/3.1/runtime) Run console apps

* **Download**
  * [Mini Package](https://github.com/JA-Group/SLAutoFB/releases/tag/mini.202109262238) [[download](https://github.com/JA-Group/SLAutoFB/archive/refs/tags/mini.202109262238.zip)]
  * [Full Package](https://github.com/JA-Group/SLAutoFB/releases)

* Full config.json
  * license: รับจากผู้พัฒนา
  * runUserParallel: จำนวนที่เปิดหน้าจอใช้งานพร้อมกัน
  * runUserMin: จำนวนเวลานาที ที่ใช้งานต่อ user (ประมาณ)
  * watchVdoSec: สุ่มจำนวนเวลาวินาทีมากที่สุด ที่หยุดดู vdo (ประมาณ) (เริ่มต้น 5 วินาที)
  * proxy: กำนหด proxy สำหรับใช้งานทุก user (ถ้ากำหนดจะใช้รายการนี้ก่อนเสมอ: over all)
  * users: รายการข้อมูลผู้ใช้แต่ละ user {...},
    * open: ใช้งาน user
    * idOrUsernameOrEmail: id หรือ username หรือ email ของ user
    * password: รหัสผ่านของ user
    * id2FA: รหัส 2FA
    * profileName: โฟเดอร์สำหรับเก็บข้อมูลของ google chrome (ถ้าไม่กรอกระบบจะใช้ชื่อเดียวกับ user)
    * userAgent: สำหรับตั้งค่า userAgen
    * proxy: กำนหด proxy สำหรับ user นี้ (ถ้ากำหนดด้านบนแล้ว ระบบจะใช้งานด้านบน)
    * signIn: ลงชื่อเข้าใช้งานระบบ
    * playFeedAndWatch: ดู feed และ vdo
    * signOut: ลงชื่อออกจากระบบ
    * closeWhenSuccess: ปิด chrome เมื่อทำงานเสร็จครบตามเวลา
```json
{
	"__comment": "example full",
	"license": "xxxx-xxxx-xxxx-xxxx",
	"runUserParallel": 5,
	"runUserMin": 15,
	"watchVdoSec": 30,
	"proxy": "127.0.0.1:8080",

	"users": [
		{
			"open": true,
			"idOrUsernameOrEmail": "username",
			"password": "passw0rd",
			"id2FA": "2fa 2fa 2fa 2fa 2fa",
			"profileName": "directoryName",
			"userAgent": "Mozilla/5.0 xx yy zz",
			"proxy": "127.0.0.2:8080",
			"signIn": true,
			"playFeedAndWatch": true,
			"signOut": false,
			"closeWhenSuccess": true,
		},
	]
}
```
```json
{
	"__comment": "example minimal",
	"license": "xxxx-xxxx-xxxx-xxxx",

	"users": [
		{
			"idOrUsernameOrEmail": "username",
			"password": "passw0rd",
			"id2FA": "2fa 2fa 2fa 2fa 2fa",
		},
	]
}
```