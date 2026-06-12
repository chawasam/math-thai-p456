# math-thai-p456 — คู่มือสำหรับ Claude

เว็บ interactive สอนคณิตศาสตร์ ป.4–6 ภาษาไทย — single HTML file, ไม่มี backend, deploy ที่ Cloudflare Pages (auto-deploy ทุก push เข้า `master`).

เป้าหมายเนื้อหา: เด็กที่อ่อนสุดในห้องเข้าใจได้เอง ไม่ต้องมีครู — ประโยคสั้น ≤15 คำ, ใช้ "เรา", ตัวอย่างจากของจริง (ลูกอม/ผลไม้/เงินทอน).

---

## โครงสร้างไฟล์ (`index.html` ไฟล์เดียว)

```
<head><style>  — design system, layout, component styles, animations
<body>         — 3 screens: #sHome / #sChapters / #sLesson (tabs: เรียน/ตัวอย่าง/ฝึก)
<script>
  COMP{}            — SVG/HTML components (render เป็น string)
  CURRICULUM_P4/P5/P6 — array ข้อมูลบทเรียน (ส่วนที่เพิ่ม content บ่อยสุด)
  CURRICULUM        — รวม 3 array
  router / renderExplain / renderDemo / renderPractice / quiz engine
```

**กฎเหล็ก: ห้ามแตะ engine/COMP เวลาเพิ่มแค่ content.** เพิ่มบทเรียน = แก้แค่ `CURRICULUM_PX` array เท่านั้น (additive — ของเดิมไม่กระทบ, rollback ง่าย).

---

## ⚠️ กฎการแบ่งงาน (อ่านก่อนเขียน content เสมอ)

**ปัญหา:** Claude มี output token limit ต่อ 1 response. ถ้าเขียน data ก้อนใหญ่เกินใน Edit เดียว/response เดียว → output ขาดกลางคัน → ไฟล์พัง + เสียงานทั้งก้อน. ยิ่งถ้าถูก interrupt ระหว่างทาง ยิ่งเสียเยอะ.

**กฎ:** เขียน content ทีละก้อน **≤ ~7 บท หรือ ~130 บรรทัด ต่อ 1 Edit/response** (พิสูจน์แล้วว่าปลอดภัย). 1 grade (13 บท) = แบ่ง 2 Edit (7+6).

### เทคนิค sub-marker (ทำให้ resume ได้ถ้าถูกตัดกลาง)

1. **Placeholder เริ่มต้น** — array ใหม่วาง marker comment ไว้:
   ```js
   const CURRICULUM_P7 = [/* @@P7_DATA@@ */];
   ```
2. **Chunk 1** — Edit แทน placeholder ด้วยบทแรกๆ + ปิดท้ายด้วย sub-marker คา array ไว้ (JS valid เพราะ comment ใน array ไม่ error):
   ```js
   const CURRICULUM_P7 = [
     { id:'p7-c01', ... },
     { id:'p7-c07', ... },
     /* @@P7_TAIL@@ */
   ];
   ```
3. **Chunk 2** — Edit แทน `/* @@P7_TAIL@@ */\n];` ด้วยบทที่เหลือ + ปิด array.
4. ทุก chunk: **รายงาน 1 บรรทัดก่อน/หลัง** ไม่เงียบยาว — ให้ user เห็น progress + เห็นว่าค้างตรงไหนถ้าพัง.

> หลักการ: งานยาวต้องออกแบบให้ **"ถูกตัดกลางแล้วต่อได้"** ไม่ใช่ all-or-nothing. chunk เล็ก = ถูก interrupt เสียน้อย + margin ปลอดภัย + เห็น progress ถี่.

### Validate ทุกครั้งหลังเขียนเสร็จ (ห้ามเชื่อว่าผ่านโดยไม่รัน)

เขียน script ชั่วคราว `_validate.js` แล้ว `node _validate.js` แล้วลบทิ้ง — เช็ค:
- `eval` ทุก array ได้ (syntax ผ่าน — จับ comma หาย/typo)
- จำนวนบทครบ · ทุก field ครบ (id/title/explain/demo/practice)
- `component name` ทุกตัวมีจริงใน `COMP` (ผิด = demo ขึ้นว่างเงียบ)
- `mc` ทุกข้อ `ans` index ไม่เกิน `opts.length`
- marker comment หายหมด ไม่มี leftover

---

## Schema 1 บท

```js
{ id:'p4-c01', grade:4, chapter:1, title:'ชื่อบท', icon:'🔢',
  explain:[                              // แท็บ "เรียน" — เรียงบนลงล่าง
    {type:'text',      html:'<p>...</p>'},
    {type:'component', name:'PlaceValueChart', config:{number:250000, highlight:'แสน'}},
    {type:'highlight', html:'ข้อความเน้น (กล่องสี)'},
    {type:'example',   html:'ตัวอย่าง (กล่องเหลือง)'}
  ],
  demo:{                                 // แท็บ "ตัวอย่าง" — animation ทีละ step
    component:'PlaceValueChart',
    config:{highlight:'แสน'},            // config ฐาน — merge กับแต่ละ step
    steps:[ {label:'คำอธิบาย step', number:100000}, ... ]   // step props ทับ config
  },
  practice:[                             // แท็บ "ฝึก" — 3 ข้อ
    {type:'mc',   q:'คำถาม?', opts:['ก','ข','ค','ง'], ans:0, hint:'คำใบ้'},
    {type:'fill', q:'___ = ?', ans:'320000', hint:'คำใบ้'},   // เทียบแบบ strip comma
    {type:'drag', q:'จับคู่', pairs:[{val:'ซ้าย', lbl:'ขวา'}], hint:'คำใบ้'}
  ]
}
```

Quiz engine: ผิดครั้งที่ 1 → โชว์ hint · ครั้งที่ 2 → โชว์ปุ่มเฉลย · ถูก → confetti. ตอบครบทุกข้อ → แบนเนอร์ "เก่งมาก" + ปุ่มบทต่อไป.

---

## Component catalog (`config` ที่แต่ละตัวอ่าน)

| Component | config | ใช้กับ |
|---|---|---|
| `PlaceValueChart` | `{number, highlight}` (highlight = ชื่อหลัก: ล้าน/แสน/หมื่น/พัน/ร้อย/สิบ/หน่วย) | จำนวนนับ, ทศนิยม |
| `FractionBar` | `{numerator, denominator}` | เศษส่วน, ทศนิยม |
| `ColumnCalc` | `{rows:['123','×  3'], op:'+', result:'369'}` | บวก/ลบ/คูณ/หาร ตั้งหลัก |
| `ClockFace` | `{hour, minute}` | เวลา |
| `ShapeCanvas` | `{shape, label, dims}` — shape: square/rectangle/triangle/circle/parallelogram/rhombus/trapezoid/cube · dims: `{side/w/h/r}` | เรขาคณิต, พื้นที่, ปริมาตร |
| `BarChart` | `{data:[{label,value}]}` | แผนภูมิ, สถิติ |
| `NumberLine` | `{min, max, mark, step}` | เส้นจำนวน, การวัด |
| `AngleTool` | `{degrees}` | มุม |
| `EquationBalance` | `{left, right, balanced}` | สมการ |
| `TextVis` | `{lines:['บรรทัด1','บรรทัด2']}` | fallback ทั่วไป (โจทย์ปัญหา, ร้อยละ, ทิศ) |

ต้องการ visual ใหม่ที่ไม่มี → เพิ่มฟังก์ชันใน `COMP{}` (คืน HTML string, render ใน `.comp-wrap`) แล้วค่อยอ้างใน config. **นี่คือการแตะ engine — ทำแยก commit จาก content.**

---

## ขยายงานในอนาคต (วิชาใหม่ / grade ใหม่ / โจทย์เพิ่ม)

- **เพิ่มบท/โจทย์ใน grade เดิม** — แก้แค่ array, ทำตามกฎแบ่งงานข้างบน.
- **เพิ่ม grade ใหม่ (เช่น ป.1–3)** — เพิ่ม `CURRICULUM_PX = [...]`, ใส่ใน `CURRICULUM` รวม, เพิ่ม grade card ใน `#sHome` + สี `--pX`.
- **เพิ่มวิชาใหม่ (เช่น วิทยาศาสตร์)** — pattern เดิมขยายได้ แต่ scale ใหญ่ขึ้นควรพิจารณาแยกไฟล์ต่อวิชา (`math.html` / `science.html`) หรือแยก data ออกเป็น `curriculum/*.js` โหลดทีหลัง เพื่อไม่ให้ไฟล์เดียวบวมจน edit ลำบาก. **ตัดสินใจตอน data รวมเกิน ~2000 บรรทัด.**
- ไม่ว่าขยายแบบไหน — **กฎแบ่งงาน ≤7 บท/Edit + validate + รายงานทุก chunk ใช้เหมือนเดิมเสมอ.**

---

## Deploy

```bash
git add index.html        # add เฉพาะไฟล์ที่แก้ — อย่า git add . (.wrangler/ เป็น cache ห้าม commit)
git commit -m "..."
git push                  # → Cloudflare Pages auto-deploy → https://math-thai-p456.pages.dev
```

ยืนยันหลัง push: เปิด pages.dev จริง กดเข้าบท ดู 3 แท็บ — deploy "success" บน CF ≠ feature ทำงาน เสมอเช็ค behavior จริง.
