# Travel Wrapped Studio — Follow Camera V3

เว็บสร้างคลิปสรุปการเดินทางแนวตั้ง พร้อมลูกโลก 3D และกล้องติดตามยานพาหนะ

## Deploy ฟรีด้วย GitHub Pages

1. สร้าง repository ชื่อ `travel-wrapped` แบบ Public ที่ https://github.com/new (GitHub Free รองรับ Pages สำหรับ public repositories)
2. แตก ZIP แล้วอัปโหลดไฟล์ `index.html`, `README.md` และ `.nojekyll` ไปไว้ที่ root ของ repository (ไฟล์ .nojekyll เป็นไฟล์ซ่อนและไม่จำเป็นสำหรับ HTML นี้)
3. Commit ไฟล์ลง branch `main`
4. ไปที่ Settings → Pages → Build and deployment → Source: Deploy from a branch
5. เลือก `main` และ `/(root)` แล้วกด Save
6. เมื่อ deployment สำเร็จ เปิด URL ที่แสดงใน Settings → Pages เช่น `https://YOUR-USERNAME.github.io/travel-wrapped/`

คู่มือ: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## ใช้งาน

- ไม่ต้องติดตั้ง Node.js, npm, API key, database หรือ backend
- ภาพแผนที่ฝังอยู่ใน HTML; ไม่ต้องโหลดแผนที่จากเว็บภายนอก
- มีปลายทาง ประจวบคีรีขันธ์ ชลบุรี ฉะเชิงเทรา และฮอกไกโด (พิกัดกลางเกาะโดยประมาณ)
- โหมด Follow Aircraft, Follow Wide และ Globe; ความเร็ว 0.5–5 วินาทีต่อเส้นทาง
- ตั้งค่า 720p/1080p และเป้าหมาย 30/60 FPS; ส่งออก MP4 หรือ WebM ตามที่เบราว์เซอร์รองรับ
- แนะนำ Chrome ที่เปิด hardware acceleration; FPS จริงขึ้นกับอุปกรณ์
- ระยะทางเป็นระยะเส้นโค้งบนผิวโลกโดยประมาณ ไม่ใช่เส้นทางถนนหรือเที่ยวบินจริง
- เส้นทางเดโมเป็นข้อมูลสมมติ ไม่ใช่ประวัติการเดินทางจริง

## ข้อมูลและความเป็นส่วนตัว

ข้อมูลทริปและการตั้งค่าเก็บไว้ใน localStorage ของเบราว์เซอร์ที่ใช้งาน แยกตาม URL path; ไม่ซิงก์ข้ามเครื่องและไม่ถูกอัปโหลดไปยัง GitHub โดยแอปนี้ เว็บไซต์ GitHub Pages เป็นเว็บไซต์สาธารณะตามปกติ อย่า commit ข้อมูลส่วนตัวลงใน repository

ถ้าย้ายจากไฟล์ HTML เดิม ให้กดบันทึก JSON ในเวอร์ชันเดิม แล้วนำเข้า JSON บนเว็บไซต์ใหม่ ข้อมูลในเบราว์เซอร์เดิมจะไม่ย้ายอัตโนมัติ
