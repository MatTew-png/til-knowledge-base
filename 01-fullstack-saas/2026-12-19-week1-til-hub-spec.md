---
title: "Week 1–2 Spec: til-hub-web"
date: 2026-12-19
track: fullstack
tags: [spec, astro, typescript, tailwind, mini-project]
---

# 🟦 Week 1–2 Mini-Project Spec: `til-hub-web`

## 1. เป้าหมาย (Goal)
สร้างเว็บ Dashboard ส่วนตัวสำหรับอ่านและค้นหาโน้ต Markdown จาก `til-knowledge-base` ให้เปิดดูความรู้ของตัวเองได้เร็ว สวย และใช้งานได้จริงทุกวัน

## 2. ขอบเขตฟีเจอร์ (Max 3 Core Features — กัน Scope บาน)
1. **Markdown Reader & Index**: อ่านไฟล์ `.md` พร้อม Frontmatter (`title`, `date`, `track`, `tags`) แสดงรายการเรียงตามวันล่าสุด
2. **Track Filter + Instant Search**: กรองตาม 4 Track และค้นหาคำในหัวข้อ/Tag แบบทันทีฝั่ง Client
3. **Clean Reading UX**: รองรับ Dark Mode, Syntax Highlighting และปุ่ม Copy Code

## 3. Tech Stack
- **Framework:** Astro (Content Collections) หรือ Vue 3 + Vite
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Deploy:** Cloudflare Pages หรือ GitHub Pages

## 4. แผนทำงาน 10 วันทำการ (วันละ 30–60 นาที)
- **Day 1:** วาง Spec & เตรียมโครงสร้างโฟลเดอร์ ✅ (เสร็จวันนี้)
- **Day 2–3:** Init โปรเจกต์ + ตั้งค่าอ่านไฟล์ Markdown + Frontmatter Schema
- **Day 4–5:** สร้างหน้า Index รวมรายการ + Track Filter Tabs
- **Day 6–7:** เพิ่ม Instant Search + หน้ารายละเอียดบทความ (Markdown Styling)
- **Day 8:** เพิ่ม Dark Mode + ปุ่ม Copy Code + ตรวจ Edge Cases
- **Day 9:** ปรับ Responsive มือถือ/เดสก์ท็อป + แคปภาพหน้าจอ
- **Day 10:** Deploy จริง + เขียน `README.md` + สรุป 3 สิ่งที่ได้เรียนรู้ลง `til-knowledge-base`
