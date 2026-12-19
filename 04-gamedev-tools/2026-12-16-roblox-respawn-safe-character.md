---
title: "จัดการ Character Respawn ใน Roblox Luau ไม่ให้ Reference ค้าง"
date: 2026-12-16
track: gamedev-tools
tags: [roblox, luau, character, respawn]
summary: "วิธีผูก CharacterAdded คู่กับเช็กตัวละครที่มีอยู่แล้ว เพื่อกันบั๊กสคริปต์หยุดทำงานหลังผู้เล่นตายเกิดใหม่"
---

## 1. ปัญหา (Problem)
ถ้าแคช `local humanoid = player.Character:WaitForChild("Humanoid")` ไว้แค่ตอนเริ่มเกม พอผู้เล่นตายแล้วเกิดใหม่ ตัวแปรเดิมจะชี้ไปที่ `Humanoid` เก่าที่ถูกทำลายไปแล้ว

## 2. วิธีแก้ (Solution)
```lua
local Players = game:GetService("Players")

local function onCharacterAdded(character: Model)
	local humanoid = character:WaitForChild("Humanoid") :: Humanoid
	humanoid.Died:Connect(function()
		-- ทำความสะอาด state ที่ผูกกับตัวละครรอบนี้
	end)
end

Players.PlayerAdded:Connect(function(player: Player)
	player.CharacterAdded:Connect(onCharacterAdded)
	if player.Character then
		onCharacterAdded(player.Character)
	end
end)
```

## 3. สิ่งที่ได้เรียนรู้ (Key Takeaway)
- อย่าแคช `Character`/`Humanoid` ข้ามชีวิต ให้ผูก logic ใหม่ทุกครั้งใน `CharacterAdded` และเช็ก `if player.Character` เผื่อตัวละครเกิดก่อน event ทำงาน
