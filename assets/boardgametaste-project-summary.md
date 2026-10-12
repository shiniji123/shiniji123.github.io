# BoardgameTaste — สรุปผลงานและระบบ

ตรวจจากโค้ด การตั้งค่า deployment และเว็บไซต์เมื่อ 13 ตุลาคม 2026

## เว็บไซต์หลักและ Portfolio

- **เว็บแอปหลัก:** https://boardgametaste-free.anucha143.workers.dev/en/
- **Portfolio สำหรับแนบผลงาน:** https://anucha143.github.io/
- **ซอร์สแอป:** https://github.com/anucha143/boardgame-taste
- **ซอร์ส Portfolio:** https://github.com/anucha143/anucha143.github.io

BoardgameTaste เป็นเว็บค้นหาบอร์ดเกม จัดการคลังส่วนตัว บันทึกการเล่น และแชร์รสนิยมผ่านโปรไฟล์ ไม่ใช่เว็บไซต์สร้างหรือเล่นเกมออนไลน์ ส่วน GitHub Pages เป็นหน้าประวัติและผลงานที่ลิงก์มาหาแอปนี้

## Stack ที่ใช้

| ส่วน | เทคโนโลยี | หน้าที่ |
| --- | --- | --- |
| ภาษา | TypeScript, SQL | เว็บ/API และฐานข้อมูล |
| UI | React 19, Next.js 16 | หน้าเว็บและโครงสร้างแอป |
| Design | Tailwind CSS 4, Base UI, Lucide, Motion | รูปแบบหน้าจอ dialog ไอคอน และการเคลื่อนไหว |
| Database | Supabase PostgreSQL | โปรไฟล์ คลังเกม ประวัติ และแคตตาล็อก |
| Identity/privacy | Supabase Auth, RLS | บัญชีผู้ใช้และสิทธิ์เข้าถึงข้อมูล |
| Files | Supabase Storage | สื่อของผู้ใช้ |
| Production hosting | Cloudflare Workers + Static Assets | แจกไฟล์เว็บและ thin API gateway |
| Image delivery | Cloudflare Images binding | การจัดส่ง/ประมวลผลภาพตามเส้นทางที่ตั้งค่าไว้ |
| Game source | BGG XML API, fast-xml-parser | นำเข้ารายละเอียดเกมจาก BoardGameGeek |
| Validation | Zod | ตรวจข้อมูลขาเข้า |
| Social export | Canvas PNG, qrcode | การ์ดภาพและ QR โปรไฟล์ |
| Tests | Vitest, Testing Library, Playwright, axe | ทดสอบ logic, UI, user journey และ accessibility |
| Tooling | Node.js 24+, npm, ESLint, Prettier, Wrangler, Supabase CLI | พัฒนา ตรวจโค้ด build และ deploy |
| Automation | GitHub Actions | CI และ production maintenance; ตรวจพบตัวแปรเปิด maintenance เป็น true |
| SEO | Metadata, canonical, sitemap, Search Console | ช่วยค้นพบและตรวจการจัดทำดัชนี |

มี OpenNext เป็น dependency/ทางเลือก deployment ในโครงการ แต่ production ปัจจุบันใช้ static split + thin Worker gateway ไม่ควรอธิบายว่า production รัน Next.js server เต็มรูปแบบบน Vercel

## ฟีเจอร์ที่มีในโครงการ

- ค้นหาเกมและกรองจำนวนผู้เล่น เวลา ความซับซ้อน หมวดหมู่ และกลไกเกม
- เรียงผลค้นหาและเลือก Cards/List/Compact table
- จัดเก็บสถานะเกม เช่น Owned, Favourite และ Want to play
- ปักหมุดเกมบนโปรไฟล์ แยกจากสถานะ Favourite
- บันทึกการเล่นและดูประวัติ/สถิติ
- คำแนะนำเกมพร้อมเหตุผลจากระบบที่มีอยู่ ไม่ใช่ข้ออ้างว่าใช้ LLM แนะนำทุกคำขอ
- โปรไฟล์สาธารณะและการตั้งค่าความเป็นส่วนตัว พร้อม report/block ผู้ใช้อื่น
- เลือกเกมสำหรับคืนนี้และ shortlist ที่เก็บในเบราว์เซอร์แยกตามบัญชี
- แชร์โปรไฟล์ คัดลอกข้อความ/ลิงก์ และดาวน์โหลด PNG พร้อมข้อความที่เขียนเอง
- แคชผลค้นหาสาธารณะบางประเภท 60 วินาที; ไม่ได้หมายความว่าทุกคำขอจะเข้าแคช

## การไหลของข้อมูล

ผู้ใช้ → Cloudflare Static Assets/Worker → Supabase และบริการ BGG ตามความจำเป็น

ชื่อเกมในแคตตาล็อกและรายละเอียดเกมมีระดับความครบถ้วนต่างกัน ระบบเติมรายละเอียดและใช้แคชเพื่อลดการเรียกต้นทาง จึงไม่ควรอ้างว่ามีภาพและข้อมูลครบทุกเกมเท่ากับ BGG

## Social card รอบนี้

ต่อยอด Share profile ให้เลือกได้สูงสุด 9 เกมและจัด 3 × 3 เมื่อครบ 9 เกม พร้อมชื่อผู้ใช้ ข้อความ และภาพปก ส่งออก PNG 1080 × 1350 สำหรับโพสต์ Social ได้ เก็บการเลือก Favourite/Owned เดิมไว้ ไม่เปลี่ยนสถานะเกมหรือเปิดเผยคลังทั้งหมดอัตโนมัติ

โปรไฟล์ส่วนตัวไม่ใส่ QR ไปโปรไฟล์ ภาพที่ดาวน์โหลดมีเฉพาะข้อมูลที่ผู้ใช้เลือกใน preview การอัปโหลดโพสต์ Social เป็นการตัดสินใจของผู้ใช้ ไม่โพสต์แทนโดยอัตโนมัติ

ได้แรงบันดาลใจด้านการ์ดรวมเกมจาก https://my9games.com/en แต่ใช้แบรนด์และระบบข้อมูลของ BoardgameTaste

## ค่าใช้จ่ายและข้อจำกัด

ใช้ระบบเดิมและไม่เพิ่มบริการเสียเงินสำหรับงานนี้ การอยู่ใน free tier ขึ้นอยู่กับโควตาของแต่ละบริการ ไม่ใช่การรับประกันว่าจะฟรีโดยไม่จำกัด การยืนยัน Search Console และส่ง sitemap ไม่รับประกันอันดับหรือจำนวนหน้าที่จัดทำดัชนี

## ข้อความสั้นสำหรับแนบผลงาน

### ผลงานอื่นที่คงไว้บน Portfolio

| ผลงาน | Stack ตาม Portfolio เดิม | ขอบเขต |
| --- | --- | --- |
| ShrimpVision | Python, Flask, YOLO, Render | ตรวจจับและนับลูกกุ้งจากภาพ/วิดีโอ พร้อมเปรียบเทียบโมเดล |
| Leaf Classification Web Service | Python, Streamlit, PyTorch, CLIPSeg, ViT/DINOv2, Scikit-learn | แยกบริเวณใบไม้และจำแนกลักษณะใบ |
| MU Course Review | Python, Streamlit, Google Sheets, gspread | รีวิวรายวิชา บัญชีผู้ใช้ และขั้นตอนตรวจอนุมัติรีวิว |
| Portfolio | Jekyll, HTML, SCSS, GitHub Pages | โปรไฟล์ ประวัติการศึกษา ช่องทางติดต่อ Resume และลิงก์ผลงาน |

นำ A.V.A และ Slave Online Card Game ออกจากรายการแสดงบน Portfolio ตามคำขอ ไม่ได้ลบ repository หรือปิดบริการเกมเดิม

**BoardgameTaste — Full-stack board game discovery platform.** Built with TypeScript, React, Next.js, Supabase and Cloudflare Workers. Features include filtered discovery, saved collections, play logging, privacy-controlled profiles, and downloadable social cards. Integrates BoardGameGeek data with caching and background hydration, supported by automated UI and API tests. Developed using AI-assisted tools including Codex and Claude Code.

ข้อมูลประวัติการศึกษาและผลงานอื่นบน Portfolio คงตามข้อมูลเดิมของเจ้าของ ไม่ได้ตรวจยืนยันผลการทดลองของโครงการอื่นใหม่ในรอบนี้
