กระเป๋าเงินของฉัน — โปรเจกต์ Android สำหรับสร้าง APK

สิ่งที่รวมมา:
- แอปเว็บเวอร์ชันล่าสุดฝังไว้ใน Android WebView
- ใช้ Local Storage ใน WebView สำหรับเก็บข้อมูลบนอุปกรณ์
- เปิดใช้งานได้โดยไม่ต้องมีอินเทอร์เน็ต
- ไม่มีการเชื่อมต่อ Cloud หรือส่งข้อมูลออกจากเครื่องโดยแอปนี้
- ชื่อแอป: กระเป๋าเงินของฉัน
- Application ID: com.mymoney.manager
- เวอร์ชัน: 4.0
- Android ขั้นต่ำ: Android 6.0 (API 23)

วิธีสร้าง APK:
1. ติดตั้ง Android Studio บนคอมพิวเตอร์
2. เปิดโฟลเดอร์ MyMoneyManager ด้วย Android Studio
3. รอ Gradle Sync ให้เสร็จ และติดตั้ง Android SDK Platform 35 หากระบบถาม
4. เลือกเมนู Build > Build Bundle(s) / APK(s) > Build APK(s)
5. เมื่อสำเร็จ กด Locate เพื่อเปิดโฟลเดอร์ APK
   ตำแหน่งโดยทั่วไป: app/build/outputs/apk/debug/app-debug.apk

ข้อควรทราบ:
- ในสภาพแวดล้อมที่สร้างไฟล์นี้ไม่มี Android SDK และ Gradle จึงยังไม่ได้คอมไพล์เป็นไฟล์ .apk จริง
- ไฟล์ ZIP นี้เป็น Android Studio project source ที่พร้อมนำไป Build APK
- ก่อนอัปเดต/ถอนการติดตั้งแอป ควรสำรองข้อมูลใน Local Storage เพราะข้อมูลเก็บในพื้นที่ของแอป
- การถอนการติดตั้งแอปอาจลบข้อมูลภายในแอป
