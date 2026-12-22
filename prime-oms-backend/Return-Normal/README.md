# Return-Normal: บันทึกยอดหัวบิลใบคืน

ใบคืน (`/sell-order/create-return`) เก็บ Trade Discount / Shipping Fee / ยอดรวมที่หน้าเว็บคำนวณลง header

รันตามลำดับ (ต้องส่ง `--env-var token=<JWT>` ห้ามเก็บ token ลงไฟล์ เพราะ repo นี้เป็น public):

1. `01 Create Return Draft With Totals`: สร้างใบคืน draft (TEMP) พร้อมยอดหัวบิล แล้วเก็บ `returnId` ไว้
2. `02 Get Return Detail`: เช็กว่า header มี tradeDiscount / shippingFee / totalAmount ตรงกับที่ส่งไป
3. `03 Delete Return Draft`: ลบ draft ที่สร้างขึ้นมาทดสอบ
4. `04 Get Return List`: รันแยกได้ (ไม่ขึ้นกับ 01-03) เช็กว่าทุกแถว `platformOrderRef` = `platformOrderRefDisplay` = `customerOrderRef`
5. `05 Reject Platform Order Ref Over 100`: รันแยกได้ `platform_order_ref` 101 ตัวอักษรต้องได้ 422
6. `07 Create Return Draft With Ship To` → `08 Get Return Detail Ship To` → `09 Delete Return Ship To Draft`: ใบคืนบันทึก Ship-to (code / name / address) และ detail คืนค่าที่ถอดรหัสแล้ว (ตั้งแต่ PR #1076)

ขั้น 01 ส่ง `platform_order_ref` แยกจาก `customer_order_ref`; ขั้น 02 เช็กว่า header คืน `platformOrderRef` ค่าเต็มและ `customerOrderRef` คงเดิม

```bash
npx @usebruno/cli@2 run prime-oms-backend/Return-Normal --env Dev --env-var token=<JWT>
```
