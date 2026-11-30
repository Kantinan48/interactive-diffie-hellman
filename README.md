# 🔐 Diffie-Hellman Key Exchange Visualizer

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

สื่อการเรียนรู้แบบอินเทอร์แอคทีฟ (Interactive Web Visualizer) สำหรับอธิบายหลักการทำงานของ **Diffie-Hellman Key Exchange** ทั้งในรูปแบบเปรียบเทียบ **การผสมสี (Color Mixing Analogy)** และ **การคำนวณทางคณิตศาสตร์ (Modular Arithmetic)** เพื่อให้เห็นภาพการสร้างกุญแจลับร่วมกันผ่านเครือข่ายสาธารณะได้อย่างชัดเจน

---

## 📸 Preview

> 💡 **คำแนะนำการใส่ภาพ:** ให้สร้างโฟลเดอร์ชื่อ `images` หรือ `assets` ใน Repo ของคุณ แล้วนำภาพแคปหน้าจอเว็บมาวางตั้งชื่อว่า `preview.png` (หรือลากรูปมาวางในหน้าแก้ไข README บนเว็บ GitHub โดยตรงก็ได้เช่นกัน)

![Diffie-Hellman Visualizer Preview](./assets/preview.png)

---

## ✨ Key Features

* **🎨 Dual-Mode Visualization:** สลับมุมมองได้ 3 รูปแบบ ได้แก่ `สี + สูตร`, `เฉพาะการผสมสี` และ `เฉพาะคณิตศาสตร์`
* **⏯️ Step-by-Step Walkthrough:** กดดูลำดับการทำงานทีละขั้นตอน (ขั้นที่ 1 - 4) พร้อมแสดงมุมมองของ **Alice**, **Bob** และผู้ดักฟัง **Eve** บนเครือข่ายสาธารณะ
* **🧮 Interactive Playground:** ทดลองปรับเปลี่ยนค่า $g$ (Base), $n$ (Prime), $x$ (Alice's Private Key) และ $y$ (Bob's Private Key) พร้อมระบบสุ่มตัวเลขและแจ้งเตือนเมื่อค่า $n$ ไม่ใช่จำนวนเฉพาะ
* **∑ Dynamic Formula Cheat Sheet:** สรุปสูตรและบทพิสูจน์ทางคณิตศาสตร์ที่อัปเดตตัวเลขตามค่าที่ป้อนแบบเรียลไทม์
* **💻 Ready-to-Run Code Snippets:** มีโค้ดตัวอย่างทั้ง **Python** และ **JavaScript** พร้อมปุ่มคัดลอกไปทดสอบได้ทันที

---

## 📐 How It Works (สรุปสมการ)

1. **Public Parameters:** ทั้งสองฝ่ายตกลงใช้ค่าฐาน $g$ และจำนวนเฉพาะ $n$ ร่วมกัน
2. **Private Keys:** Alice แอบเลือกเลขลับ $x$ และ Bob แอบเลือกเลขลับ $y$ (เก็บไว้เป็นความลับ)
3. **Public Key Exchange:**
   $$X = g^x \bmod n \quad (\text{Alice} \rightarrow \text{Bob})$$
   $$Y = g^y \bmod n \quad (\text{Bob} \rightarrow \text{Alice})$$
4. **Shared Secret Key:**
   $$K_A = Y^x \bmod n$$
   $$K_B = X^y \bmod n$$
   โดยที่ $K_A = K_B = g^{xy} \bmod n$

---

## 🚀 Quick Start & Deployment

โปรเจกต์นี้พัฒนาแบบ **Single-File Architecture** (รวมโค้ดทั้งหมดไว้ในไฟล์เดียว) ไม่ต้องติดตั้ง Dependencies เพิ่มเติม

### รันบนเครื่อง (Local)
1. Clone repository นี้:
   ```bash
   git clone https://github.com/YOUR_USERNAME/diffie-hellman-visualizer.git
   ```
2. เปลี่ยนชื่อไฟล์ `diffie_hellman_visual.html` เป็น `index.html` แล้วดับเบิลคลิกเปิดผ่านเบราว์เซอร์ได้เลย

### เปิดใช้งานบน GitHub Pages
1. อัปโหลดไฟล์ `index.html`, `README.md` และโฟลเดอร์ `assets/` ขึ้น GitHub
2. ไปที่แท็บ **Settings** > **Pages**
3. ในหัวข้อ **Build and deployment** เลือก Branch เป็น `main` และโฟลเดอร์เป็น `/ (root)` แล้วกด **Save**
