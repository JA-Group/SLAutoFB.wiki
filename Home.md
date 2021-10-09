**SL Auto FB**

* Envelopment
  * [.NET Core 3.1](https://dotnet.microsoft.com/download/dotnet/3.1/runtime) Run console apps

* **Download**
  * [Mini Package](https://github.com/JA-Group/SLAutoFB/releases/tag/mini.202109262238) [[download](https://github.com/JA-Group/SLAutoFB/archive/refs/tags/mini.202109262238.zip)]
  * [Full Package](https://github.com/JA-Group/SLAutoFB/releases)

* Full config.json
  * license: รับจากผู้พัฒนา

  * runUserParallel: จำนวนที่เปิดหน้าจอใช้งานพร้อมกัน
  * runUserMin: จำนวนเวลานาที ที่ใช้งานต่อ user
  * proxy: กำนหด proxy สำหรับใช้งานทุก user

  * featurePlayFeedAndWatch: ระบบดู feed และ vdo
  * watchVdoSec: สุ่มจำนวนเวลาวินาทีมากที่สุด ที่หยุดดู vdo
  
    * featureLikeFeedOrWatch: กดไลค์ feed หรือ vdo
    * likeFeedOrWatchNo: จำนวนที่กดไลค์ feed หรือ vdo

    * featureShareFeedOrWatch: กดแชร์ feed หรือ vdo
    * shareFeedOrWatchNoซ จำนวนที่แชร์ feed หรือ vdo

  * featureFollowPage: ระบบกดติตดามเพจ
  * followPageNoPerRun: จำนวนที่กดติดตามเพจต่อ
  * followPageKey: หัวข้อที่จะให้ระบบสุ่มค้นหา

  * featurePost: ระบบสุ่มโพสข้อความส่วนตัว

  * users: รายการข้อมูลผู้ใช้แต่ละ user {...},
    * open: ใช้งาน user

    * idOrUsernameOrEmail: id หรือ username หรือ email ของ user
    * password: รหัสผ่านของ user
    * id2FA: รหัส 2FA

    * profileName: โฟเดอร์สำหรับเก็บข้อมูลของ google chrome (ถ้าไม่กรอกระบบจะใช้ชื่อเดียวกับ user)
    * userAgent: สำหรับตั้งค่า userAgen
    * proxy: กำนหด proxy สำหรับ user นี้ (ถ้ากำหนดด้านบนแล้ว ระบบจะใช้งานด้านบน)

    * signIn: ลงชื่อเข้าใช้งานระบบ
    * playFeedAndWatch: ดู feed หรือ vdo
    * likeFeedOrWatch: กดไลค์ feed หรือ vdo
    * shareFeedOrWatch: กดแชร์ feed หรือ vdo
    * followPage: กดติตดามเพจ
    * postPage: โพสข้อความส่วนตัว
    * signOut: ลงชื่อออกจากระบบ
    * closeWhenSuccess: ปิด chrome เมื่อทำงานเสร็จครบตามเวลา

  * userLogProcessDetail: แสดงรายละเอียดการขณะโปรแกรมทำงาน
  * userLogProcessFail: แสดงข้อผิดพลาดขณะโปรแกรมทำงาน

```json
{

	"__comment": "example full",

	"license": "xxxx-xxxx-xxxx-xxxx",

	"runUserParallel": 5,
	"runUserMin": 15,
	"proxy": "127.0.0.1:8080",

	"featurePlayFeedAndWatch": true,
	"watchVdoSec": 30,

		"featureLikeFeedOrWatch": true,
		"likeFeedOrWatchNo": 2,

		"featureShareFeedOrWatch": true,
		"shareFeedOrWatchNo": 1,

	"featureFollowPage": true,
	"followPageNoPerRun": 4,

	"featurePost": true,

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
			"likeFeedOrWatch": true,
			"shareFeedOrWatch": true,
			"followPage": true,
			"postPage": true,
			"signOut": false,
			"closeWhenSuccess": true,
		},
	],

	"userLogProcessDetail": false,
	"userLogProcessFail": false,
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