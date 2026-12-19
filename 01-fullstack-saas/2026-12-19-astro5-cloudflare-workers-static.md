---
title: "Deploy Astro 5 Static Site ขึ้น Cloudflare Workers พร้อม Observability"
date: 2026-12-19
track: fullstack
tags: [astro, cloudflare, wrangler, workers, deploy]
summary: "วิธีตั้งค่า wrangler.jsonc เพื่อเสิร์ฟ Static Assets ของ Astro บน Cloudflare Workers พร้อมเปิด Logs และ Traces"
---

## 1. ปัญหา / บริบท (Problem / Context)
ต้องการ Deploy เว็บ Static ที่สร้างด้วย Astro 5 (`./dist`) ขึ้น Cloudflare Workers โดยไม่ต้องตั้ง SSR Adapter ให้ซับซ้อน และอยากดู Logs/Traces ได้ตั้งแต่แรก

## 2. วิธีแก้ (Solution)
สร้างไฟล์ `wrangler.jsonc` ที่ root ของโปรเจกต์:
```jsonc
{
  "name": "til-hub-web",
  "compatibility_date": "2026-12-19",
  "assets": {
    "directory": "./dist",
    "not_found_handling": "404-page"
  },
  "observability": {
    "enabled": true,
    "traces": {
      "enabled": true
    }
  }
}
```
จากนั้นรัน:
```bash
npm run build && npx wrangler deploy
```

## 3. สิ่งที่ได้เรียนรู้ (Key Takeaway)
- Cloudflare Workers รองรับ Static Assets โดยตรงผ่านคีย์ `"assets": { "directory": "./dist" }` ไม่จำเป็นต้องใช้ Pages แยกหรือลง Adapter เพิ่มสำหรับเว็บ Static
- ต้องเปิดทั้ง `observability.enabled` และ `observability.traces.enabled` เพื่อให้ Traces ทำงานครบ
