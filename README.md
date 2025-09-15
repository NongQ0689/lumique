# LUMIQUE Product Showcase (Static Site)

เว็บหน้าเดียวสำหรับโชว์สินค้าโคมไฟ — deploy ได้ทั้ง **GitHub Pages** และ **Netlify**

## โครงสร้าง
- `index.html` — หน้าเว็บหลัก
- `styles.css` — สไตล์
- `script.js` — สคริปต์เล็กน้อย (ปีลิขสิทธิ์)
- `assets/images/*` — รูปภาพ (ใส่ของจริงแทนที่ไฟล์ placeholder)
- `netlify.toml` — ตั้งค่า Netlify (เปิด Forms)

## Deploy แบบเร็วมาก (Netlify)
1. สร้าง repo บน GitHub แล้วอัปโหลดไฟล์ทั้งหมดนี้
2. ไปที่ [Netlify](https://app.netlify.com/) → **Add new site** → **Import an existing project**
3. เลือก GitHub → เลือก repo นี้ → กด Deploy (ไม่มี Build command)
4. Netlify จะให้โดเมน `*.netlify.app` และเปิดใช้ฟอร์มอัตโนมัติ (เพราะมี `data-netlify="true"`)

## Deploy GitHub Pages
1. push repo ไป GitHub
2. ไปที่ **Settings → Pages → Branch: `main` (หรือ `master`) / folder: `/ (root)`** → Save
3. URL จะเป็น `https://<username>.github.io/<repo>`

## เปลี่ยนภาพ
แทนที่ภาพใน `assets/images/*.jpg` ด้วยรูปสินค้าจริงของคุณ ชื่อไฟล์เดิมได้เลย

## ฟอร์ม (Netlify)
- ฟอร์มใน `index.html` มี `data-netlify="true"` และ hidden input `form-name` พร้อมใช้งาน
- เมื่อมีคนส่งข้อความ จะไปอยู่ที่ **Netlify → Forms**

