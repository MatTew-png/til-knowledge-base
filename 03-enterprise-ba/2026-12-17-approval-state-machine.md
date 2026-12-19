---
title: "ออกแบบ State Machine สำหรับระบบ Approval ไม่ให้สถานะข้ามขั้น"
date: 2026-12-17
track: enterprise-ba
tags: [state-machine, workflow, audit-log, architecture]
summary: "กำหนด Allowed Transitions เป็น Map ชัดเจนแทน if-else กระจัดกระจาย เพื่อกันบั๊กสถานะเอกสารเพี้ยน"
---

## 1. ปัญหา (Problem)
ระบบอนุมัติเอกสาร (เช่น PO / ใบเบิก) มักเกิดบั๊ก เช่น เอกสารที่ `REJECTED` ไปแล้วถูกกด `APPROVE` ซ้ำได้ เพราะเช็กสถานะด้วย `if` กระจายอยู่หลายจุด

## 2. วิธีแก้ (Solution)
```ts
type DocStatus = 'DRAFT' | 'SUBMITTED' | 'APPROVED' | 'REJECTED';

const ALLOWED_TRANSITIONS: Record<DocStatus, DocStatus[]> = {
  DRAFT: ['SUBMITTED'],
  SUBMITTED: ['APPROVED', 'REJECTED'],
  APPROVED: [],
  REJECTED: ['DRAFT'],
};

export function canTransition(from: DocStatus, to: DocStatus): boolean {
  return ALLOWED_TRANSITIONS[from].includes(to);
}
```

## 3. สิ่งที่ได้เรียนรู้ (Key Takeaway)
- ใช้ Transition Table จุดเดียวเป็น Single Source of Truth แล้วบันทึก `(from_status, to_status, actor_id, timestamp)` ลง `audit_logs` ทุกครั้ง
