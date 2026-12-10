# MedTour · เม็ดถั่ว (GitHub Pages)

ไฟล์ชุดนี้ = หน้าแอปบน GitHub Pages (ไอคอนสวยตอน Add to Home Screen + จำเครื่องได้)
ข้อมูลทั้งหมดยังอยู่ใน Google Sheet เดิม — หน้านี้แค่ส่งคำสั่งไปที่ Apps Script (/exec)

## ติดตั้งครั้งแรก
1. Apps Script: วาง `Code.gs` + `Index.html` ใหม่ → รัน `setup()` 1 ครั้ง → Deploy → Manage deployments → ✏️ → New version
2. คัดลอก Web app URL (`https://script.google.com/macros/s/…/exec`) ไปวางใน `config.js`
3. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้น repo (เช่น `medimao/medtour`) → Settings → Pages → Deploy from branch `main` / root
4. ชีต Config → `PUBLIC_URL` = ลิงก์ Pages (เช่น `https://medimao.github.io/medtour/`)

## อัปเดตครั้งต่อไป
`Index.html` ใน Apps Script กับ `index.html` ที่นี่ = **ไฟล์เดียวกัน** (คัดลอกไปวางทั้งสองที่)
ถ้าแก้แค่ Code.gs → New version อย่างเดียว ไม่ต้องแตะ GitHub

© 2026 MediMao by ChiepzzGolf
