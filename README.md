# The Reaping — ขึ้นเว็บด้วย Vercel + Firebase (ฟรี)

ไฟล์ในโฟลเดอร์นี้
- `index.html` ตัวเกม (ไฟล์เดียว)
- `database.rules.json` กฎของฐานข้อมูล ใช้ตอนตั้งค่า Firebase

## ขั้นที่ 1 — ตั้งค่า Firebase (ประมาณ 5 นาที)
1. เข้า https://console.firebase.google.com แล้วกด **Add project** ตั้งชื่ออะไรก็ได้ (ปิด Google Analytics ได้)
2. เมนูซ้าย **Build → Authentication → Get started → Sign-in method → Anonymous → Enable → Save**
3. เมนูซ้าย **Build → Realtime Database → Create database** เลือก location (เช่น Singapore) แล้วเลือก **Start in locked mode**
4. ในหน้า Realtime Database ไปแท็บ **Rules** ลบของเดิม แล้ววางข้อความทั้งหมดจาก `database.rules.json` → กด **Publish**
5. กดรูปเฟือง **Project settings → General** เลื่อนลงไปที่ **Your apps** กดไอคอน **</>** (Web) ตั้งชื่อแอป ไม่ต้องติ๊ก Hosting → กด Register
6. จะเห็นโค้ด `firebaseConfig = { ... }` ให้คัดลอกค่า `apiKey`, `authDomain`, `databaseURL`, `projectId`, `appId`
   - ถ้าไม่มี `databaseURL` ให้ไปคัดลอกลิงก์จากหน้า Realtime Database (ขึ้นต้นด้วย https:// ลงท้ายด้วย firebasedatabase.app หรือ firebaseio.com)
7. เปิด `index.html` ด้วยโปรแกรมแก้ข้อความ หา `window.FIREBASE_CONFIG` ใกล้ ๆ บนสุดของไฟล์ แล้วแทนที่คำว่า "ใส่ ..." ด้วยค่าที่คัดลอกมา แล้วเซฟ

## ขั้นที่ 2 — ขึ้น Vercel
1. สมัคร https://github.com (ถ้ายังไม่มี) → กด **New repository** ตั้งชื่อ เช่น `the-reaping` → Create
2. ในหน้า repository กด **uploading an existing file** แล้วลาก `index.html` ขึ้นไป → **Commit changes**
3. สมัคร https://vercel.com ด้วยบัญชี GitHub → **Add New → Project** → เลือก repository `the-reaping` → **Import**
4. Framework Preset เลือก **Other** แล้วกด **Deploy**
5. ได้ลิงก์ประมาณ `https://the-reaping.vercel.app` ส่งให้เพื่อนได้เลย เพื่อนไม่ต้องสมัครอะไร

## เล่น
- คนหนึ่งกด **สร้างห้องใหม่** (ตั้งโค้ดเองได้) แล้วบอกโค้ดเพื่อน
- เพื่อนพิมพ์โค้ดในช่อง **โค้ดห้องของเพื่อน** → เข้าห้อง
- ชื่อเพื่อนจะขึ้นในล็อบบี้เมื่อเข้าสำเร็จ แล้วโฮสต์กดเริ่มเกม
- เครื่องของคนสร้างห้องเป็นตัวเดินเกม อย่าปิดหน้าเว็บระหว่างเล่น (ถ้าหลุด คนอื่นกด "รับเป็นโฮสต์แทน" ได้)

## ถ้าเจอปัญหา
- หน้าแรกขึ้นว่า "ยังไม่ได้ตั้งค่า Firebase" → ตรวจค่าที่วางใน `FIREBASE_CONFIG` ว่าครบและถูก
- กดสร้างห้องแล้วขึ้น "บันทึกไม่สำเร็จ" → ตรวจว่าเปิด Anonymous ในข้อ 1.2 แล้ว และวาง Rules ในข้อ 1.4 แล้วกด Publish
- อยากอัปเดตเกม → เอา `index.html` ใหม่ไปอัปโหลดทับใน GitHub แล้ว Vercel จะ deploy ให้เอง (อย่าลืมใส่ค่า config ใหม่อีกครั้ง)

ทั้ง Firebase (แพ็กเกจ Spark) และ Vercel (แพ็กเกจ Hobby) ใช้ฟรี ไม่ต้องผูกบัตร
