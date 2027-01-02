<h1 align="center">GTA VI ภาษาไทย สำหรับ PS5</h1>

<p align="center">
ไฟล์ <b>ELF</b> ซับไทยและฟอนต์ไทย<br>
ไม่แก้ไฟล์เกม ปิดเกมแล้วทุกอย่างกลับเป็นเหมือนเดิม
</p>

<p align="center">
  <a href="https://github.com/Modmycon/Monmycod/releases/tag/6ATG-v29"><b>ดาวน์โหลด</b></a>
</p>

<p align="center"><b>แจกฟรี ห้ามจำหน่าย</b> · โดย Modmycon</p>

---

> **เกมแท้จาก PSN บนเฟิร์มแวร์ 14.40 / 14.42 ยังใช้ภาษาไทยไม่ได้** ตั้งแต่ v25 ถ้าตรวจเจอจะแจ้งเตือนและไม่แก้เกม ส่วน v23 และรุ่นก่อนหน้า **อย่าใช้**กับเกมแบบนี้ เครื่องอาจดับ

## รองรับ

| เกม | เวอร์ชัน |
|---|---|
| GTA VI (PS5) | 01.002.001 |
| GTA VI (PS5) `PPSA01547` | 01.003.001 |
| GTA VI (PS5) `PPSA38500` | 01.003.001 |

เฟิร์มแวร์: ใช้ได้แล้วบน **12.70** และ **14.23** ส่วน 14.40 และ 14.42 เพิ่มการรองรับแล้ว แต่ยังไม่มีผลยืนยัน

v29 ทดสอบบนเครื่องจริงแล้ว (FW 12.70 เกม PPSA01547 เวอร์ชัน 01.003.001)

ใช้ไฟล์เดียวกันทั้ง PS5 ธรรมดาและ PS5 Pro โดยบน Pro ยังไม่มีผลยืนยัน

## วิธีใช้

1. PS5 ต้อง jailbreak แล้ว และเปิด ELF loader หรือ Payload Manager ไว้
2. ดาวน์โหลดไฟล์ `.elf` จาก[หน้า Releases](https://github.com/Modmycon/Monmycod/releases/tag/6ATG-v29)
3. **ปิดเกมให้สนิทก่อน**
4. ส่งไฟล์ `.elf` เข้า PS5 ด้วย Payload Manager หรือโปรแกรมส่ง payload (ELF loader ใช้พอร์ต `9021`)
5. รอข้อความ `พร้อมแล้ว เปิดเกมได้เลย` แล้วเปิดเกม
6. เมื่อขึ้น `เปิดใช้ภาษาไทยแล้ว` ก็เล่นได้เลย

ต้องส่งไฟล์ใหม่ทุกครั้งที่เปิดเกม

มีเมนูม็อดภาษาไทยให้ใช้คู่กันด้วยที่ [6ATG-Menu-Monmycod](https://github.com/Modmycon/Monmycod/tree/main/6ATG-Menu-Monmycod)

## ใช้คู่กับม็อดอะไรได้บ้าง (v29)

**✅ ลองบนเครื่องจริงแล้ว**

- เมนูม็อดภาษาไทย 6ATG-Menu-Monmycod v7 (FW 12.70 เกม 01.003.001)<br>
  เสกรถ วาร์ป โหมดอมตะ บอดี้การ์ด และอื่นๆ
- LPZ Framegen v2.0 เฉพาะเกม 01.002.001 (ลองบน FW 12.70 กับซับไทยรุ่นเก่า ยังไม่ได้ลองซ้ำกับ v29)<br>
  เพิ่มเฟรมเรต ใช้กับเกม 01.003.001 ไม่ได้<br>
  ดาวน์โหลด: https://github.com/Lilpez/LPZ-Framegen/releases

**🟡 น่าจะใช้ได้ (เทียบโค้ดแล้วไม่ทับกัน แต่ยังไม่ได้ลองคู่กันบนเครื่อง)**

- FGNG v1.0.1 (ต้องใช้ซับไทย v28 ขึ้นไป)<br>
  เพิ่มเฟรมเรต ปรับภาพ ข้ามโลโก้ตอนเปิดเกม<br>
  ดาวน์โหลด: https://github.com/Swordpdf/ps5-fgng/releases/tag/v1.0.1
- VI.QSSR v28 ของ princ3-ali (ต้องใช้คู่กับ FGNG)<br>
  เพิ่มความคมชัดของภาพ เกม 01.002.001 ต้องใช้ FGNG ไฟล์ lsfg4<br>
  ดาวน์โหลด: https://github.com/princ3-ali/VI.QSSR/releases/tag/v28.0
- VI.QSSR b12 ของ Clippy95<br>
  เพิ่มความคมชัดของภาพ<br>
  ดาวน์โหลด: https://github.com/Clippy95/VI.QSSR/releases
- Leonida Enhanced Edition v3.4.0<br>
  60 FPS, 120 Hz, แก้ฝน, ฟิลเตอร์สี, มุมกล้อง, เปลี่ยนลุค, วิทยุเพลงของตัวเอง<br>
  เกม 01.003.001 ต้องใช้ซับไทย v29 ขึ้นไป (v28 ทำให้วิทยุเพลงอาจไม่ทำงาน)<br>
  ดาวน์โหลด: https://github.com/lowbit/leonida-enhanced-edition/releases/latest
- ViceFX v1.1.2 (เกม 01.003.001 ต้องใช้ซับไทย v29 ขึ้นไป)<br>
  เพิ่มเฟรมเรต ปรับภาพ ข้ามโลโก้ มีเมนูในตัว<br>
  ดาวน์โหลด: https://github.com/windystrife/ps5-vicefx/releases
- VI-Patch v1.9.5<br>
  รวมแพตช์ เช่น 60 FPS มุมกล้อง ข้ามโลโก้<br>
  ถ้าจะเปิด "Mandy/Vicky replaces Lucia" ให้ส่ง VI-Patch ก่อนซับไทย<br>
  ถ้าใช้คู่กับ LPZ Framegen ให้ปิด 60 FPS และ 120 Hz ใน VI-Patch<br>
  ดาวน์โหลด: https://github.com/ZiZc3/VI-Patch/releases
- OpenLeonidaMenu v0.5 (ต้นฉบับเมนูม็อด ภาษาอังกฤษ)<br>
  ดาวน์โหลด: https://github.com/jamesst20/OpenLeonidaMenu/releases
- leonida-map v1.2.0<br>
  แผนที่บนมือถือหรือคอม ดูตำแหน่งตัวละครสด<br>
  ดาวน์โหลด: https://github.com/ReSo72/leonida-map/releases
- VI-VehicleMods v0.1.0<br>
  ใส่รถม็อด มีเมนูของตัวเอง<br>
  ดาวน์โหลด: https://github.com/sainsaji/VI-VehicleMods/releases
- VIModLoader beta 0.36.2<br>
  ตัวเปิดม็อด PC (.asi / .dll) บน PS5 ห้ามใส่ไฟล์ภาษา .vilang คู่กับซับไทย<br>
  ดาวน์โหลด: https://github.com/flashierpeak/VIModLoader/releases<br>
  ม็อดที่ผู้ทำ VIModLoader บอกว่าใช้ได้ (เมนูเป็นภาษาอังกฤษ):
  - Kerosene: เมนูม็อด เสกรถ คน อาวุธ https://github.com/ACDevkit/Kerosene/releases
  - Homestead: ซื้อและแต่งบ้าน (เตียง ตู้เสื้อผ้า กระจกยังใช้ไม่ได้) https://git.gtahub.st/seven/homestead/releases
  - Fight Club VI: สังเวียนต่อสู้ (เฟรมเรตลดลง) https://github.com/eyedeuh/Fight-Club-VI/releases
  - VISE: ตัวช่วยที่ม็อดบางตัวต้องมี https://github.com/letilav0/VISE/releases
  - SuperGTA: บิน ยิงเลเซอร์ (ต้องมี VISE) https://github.com/iDannyMZ/SuperGTA/releases
  - VI Emotes: ท่าทางและท่าเต้น (ต้องมี VISE) https://github.com/skicarver522/VI-Emotes/releases
  - GTAmari: กลิ้งของเป็นก้อนใหญ่ https://github.com/StackOwOFlow/GTAmari/releases
  - VICEHUSTLING: ทำธุรกิจค้าขาย (ต้องมี VISE) https://github.com/Sylvester404/VICEHUSTLING/releases
  - Real Vehicles Pack: เปลี่ยนโมเดลรถ 534 แบบ https://github.com/Politohh/gta6-real-vehicles-pack/releases

**❌ อย่าใช้พร้อมกัน**

- LPZ Framegen บนเกม 01.003.001 (ใช้กับเกมเวอร์ชันนี้ไม่ได้)
- ซับไทย v28 หรือเก่ากว่า กับ ViceFX บนเกม 01.003.001 (ใช้ที่เก็บข้อมูลเดียวกัน)
- เมนูม็อด 6ATG-Menu-Monmycod v1-v4 (ตัวหนังสือไทยในเมนูจะเพี้ยน)
- CheatRunner และ rawaim (อาจชนกัน)
- ม็อดภาษาหรือม็อดฟอนต์ตัวอื่น
- เมนูม็อด 2 ตัวพร้อมกัน
- FGNG, ViceFX, LPZ Framegen และ Leonida Enhanced Edition พร้อมกัน (แก้เรื่องเฟรมเรตเหมือนกัน เลือกตัวเดียว)
- Leonida Enhanced Edition กับ VI-Patch (ผู้ทำบอกว่าใช้ด้วยกันไม่ได้)

**💡 คำแนะนำ**

- ปิดเกมก่อน ส่งซับไทยเป็นตัวแรก แล้วค่อยส่งม็อดอื่นทีละตัว (ยกเว้นกรณี VI-Patch ด้านบน)
- ถ้ามีปัญหา ให้ลองใช้ซับไทยตัวเดียวก่อน แล้วเพิ่มม็อดทีละตัว
- โหลดม็อดจากลิงก์ของผู้ทำเท่านั้น

## ถ้าภาษาไทยไม่ขึ้น

- ปิดเกมให้สนิท แล้วเริ่มใหม่ตั้งแต่ข้อ 4
- เช็กว่าเวอร์ชันเกมตรงกับที่รองรับ
- แจ้งปัญหาที่ [Issues](https://github.com/Modmycon/Monmycod/issues) พร้อมเวอร์ชันเกม เฟิร์มแวร์ และไฟล์ `/data/6ATG-Monmycod/6ATG-Monmycod.log`

## หมายเหตุ

- สำรองเซฟก่อนใช้ และใช้โดยยอมรับความเสี่ยงเอง
- ตั้งภาษาในเกมเป็น**อังกฤษ** และเล่นแบบออฟไลน์เท่านั้น
- ตั้งแต่ v29 ข้ามโลโก้ตอนเปิดเกมให้เอง ถ้าอยากดูโลโก้ วางไฟล์เปล่าชื่อ `show_logo` ไว้ใน `/data/6ATG-Monmycod/`
- อย่าใช้พร้อมม็อดภาษาหรือม็อดฟอนต์ตัวอื่น
- อย่าใช้พร้อม CheatRunner หรือ rawaim เพราะอาจชนกัน
- VI-Patch: ถ้าจะเปิด "Mandy/Vicky replaces Lucia" ให้ส่ง VI-Patch ก่อนภาษาไทย

## สิทธิ์การใช้งาน

- งานแปลและงานฟอนต์ไทยส่วนของผู้จัดทำ © 2026 Monmycod ห้ามขาย ดัดแปลง ถอดรหัส หรือนำไปแจกต่อโดยไม่ได้รับอนุญาต
- โค้ดโปรแกรมเป็น GPL-3.0-or-later เพราะใช้ [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) โดย John Törnblom ขอซอร์สโค้ดได้ที่ [Issues](https://github.com/Modmycon/Monmycod/issues)
- ตัวเกมและส่วนของบุคคลที่สามเป็นของเจ้าของนั้นๆ
- เครดิต: decompP5VI โดย 0x6162 และ [ScriptHook VI NativeDB](https://github.com/modpapi/scripthook-vi) (CC BY 4.0) · วิธีข้ามโลโก้ โดย ZiZc3 (VI-Patch)

โปรเจกต์นี้ไม่เป็นทางการ และไม่เกี่ยวข้องกับ Rockstar Games, Take-Two หรือ Sony
