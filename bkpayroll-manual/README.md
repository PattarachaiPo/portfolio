# คู่มือผู้ใช้ — การทำเงินเดือนทีละขั้น (HTML)

เปิดไฟล์ [index.html](index.html) เพื่อเริ่ม หน้าทั้งหมดเป็น HTML ไฟล์เดียวต่อขั้น ไม่ต้องติดตั้งอะไร

| ขั้น | ไฟล์ |
|---|---|
| คู่มือการทำเงินเดือน — ภาพรวม | [index.html](index.html) |
| 1. เข้าสู่ระบบและตั้งรหัสผ่าน | [01-login.html](01-login.html) |
| 2. สร้างรอบและเตรียมข้อมูล | [02-prepare.html](02-prepare.html) |
| 3. คำนวณ ตรวจยอด และส่งขออนุมัติ | [03-calculate.html](03-calculate.html) |
| 4. อนุมัติรอบเงินเดือน (ขั้นเดียว) | [04-approve-l1.html](04-approve-l1.html) |
| 5. การอนุมัติขั้นเดียว และการใช้งานด้วย 2 คน | [05-approve-l2.html](05-approve-l2.html) |
| 6. บันทึกการจ่าย | [06-record-payment.html](06-record-payment.html) |
| 7. ยืนยันการจ่าย | [07-verify-payment.html](07-verify-payment.html) |
| 8. ปิดงวด | [08-close.html](08-close.html) |
| 9. พนักงานดูสลิปเงินเดือน | [09-payslip.html](09-payslip.html) |
| 10. ขอทำงานล่วงเวลา (OT) | [11-ot.html](11-ot.html) |
| 11. ค่าลดหย่อนภาษี (ล.ย.01) | [12-tax-relief.html](12-tax-relief.html) |
| 12. ปรับปรุงยอดงวดที่ปิดแล้ว | [13-adjustments.html](13-adjustments.html) |
| 13. รายงาน ปัญหาที่พบบ่อย และข้อควรระวัง | [10-faq.html](10-faq.html) |
| 14. ทดสอบระบบ (UAT) — ข้อมูลตั้งต้นและกรณีทดสอบเปลี่ยนค่า | [15-uat.html](15-uat.html) |

## การเปิดบน GitHub

GitHub แสดงไฟล์ `.html` เป็นซอร์สโค้ด ไม่แสดงเป็นหน้าเว็บ ให้เปิดได้ 2 ทาง:

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `/ (root)` แล้วเปิด `https://<user>.github.io/bkpayroll/manual/`
  (repo แบบ private ต้องใช้แพ็กเกจที่รองรับ Pages)
- **ในเครื่อง:** เปิด `manual/index.html` ด้วยเบราว์เซอร์ หรือผ่าน MAMP ที่ `http://localhost:8888/bkpayroll/manual/`

## ฉบับและภาพหน้าจอ

- ฉบับปัจจุบัน **rev 7 (2026-12-06)** — ต้นฉบับเดียว รวมคู่มือใน repo กับฉบับเผยแพร่ (ประวัติอยู่ท้าย [index.html](index.html))
- ภาพอยู่ที่ `img/<หน้า>-<ลำดับ>-<ชื่อ>.png` (1280×800, ภาพสลิปบนมือถือ 390×844) ถ่ายจาก **ฐานข้อมูลสาธิตที่สร้างใหม่และลบทิ้งหลังถ่าย** — พนักงานสมมติ ค่าตัวอย่าง มีแถบ “ฐานข้อมูลสาธิต” ทุกภาพ ไม่มีรหัสผ่านหรือข้อมูลจริง

## ถ่ายภาพหน้าจอใหม่ (หลังแก้หน้าจอ)

ใช้เครื่องพัฒนา (MAMP + Google Chrome + Node.js) คำสั่งเดียว:

```bash
tools/manual/capture.sh                       # ใช้ฐานข้อมูล bkpayroll_demo_manual_shots
tools/manual/capture.sh bkpayroll_demo_manual_<ชื่อ>
tools/manual/capture.sh --self-check          # ยืนยันว่าชื่อฐานข้อมูลอื่นถูกปฏิเสธ
```

สคริปต์จะ:
1. **ปฏิเสธ** ชื่อฐานข้อมูลที่ไม่ตรง `^bkpayroll_(test|demo)_manual_` — ไม่มีทางชี้ไป UAT / ระบบจริง / ฐานข้อมูลสาธิตของเจ้าของ
2. สร้างฐานข้อมูลสาธิตใหม่ด้วย `cli/demo/preview` (ค่าตัวอย่าง พนักงานสมมติ)
3. เปิดเว็บด้วย PHP built-in server บนพอร์ตชั่วคราว (`tools/manual/router.php`) — ไม่แตะ MAMP Apache และไม่แก้ `database.local.php`
4. เปิด Chrome แบบไม่มีหน้าต่าง (puppeteer-core) เข้าระบบด้วยผู้ใช้เดโม เดินรอบเงินเดือนครบ และบันทึกภาพลง `manual/img/` (ไม่ถ่ายหน้าที่มีรหัสผ่านกรอกอยู่ และหยุดถ้าไม่เห็นแถบ “ค่าตัวอย่าง”)
5. ลดขนาดภาพ (`tools/manual/optimize.php` — พาเลต 256 สี ขนาดภาพเท่าเดิม)
6. ปิดเว็บและ **ลบฐานข้อมูลนั้นทิ้ง**

ครั้งแรกสคริปต์ติดตั้ง `puppeteer-core` ใน `tools/manual/node_modules/` (ไม่อยู่ใน git) · ถ้าข้อความบนหน้าจอเปลี่ยน ให้แก้ข้อความในคู่มือให้ตรงกับภาพ (ยึดหน้าจอเป็นหลัก)
