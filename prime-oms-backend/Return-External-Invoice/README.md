# Return-External-Invoice: ใบคืนเลือก invoice SAP + Posting Date

ใบคืน no ref เลือก invoice AR Reserve ของ SAP (ตาราง `external_invoice`, นำเข้าครั้งเดียวด้วย seed) แล้วเติม batch; ตอน Create (PENDING) BE ตรวจ batch / หน่วย / ยอดคงเหลือ

รันตามลำดับ (ต้องส่ง `--env-var token=<JWT>` และ `--env-var customerCode=<รหัสลูกค้าที่มี invoice>` ห้ามเก็บลงไฟล์ เพราะ repo นี้เป็น public):

1. `01 Search External Invoices`: ค้น invoice ของลูกค้า เก็บ `docNum` ตัวแรก (อ่านอย่างเดียว)
2. `02 Search Requires Customer Code`: ไม่ส่ง `customer_code` ต้องได้ 400
3. `03 Get External Invoice Lines`: batch ของ `docNum` พร้อม `returned_qty` / `remaining_qty` เก็บสินค้า/batch แรก (อ่านอย่างเดียว)
4. `04 Get External Invoice Lines Not Found`: doc_num ที่ไม่มีต้องได้ 404
5. `05 Create Return Draft With External Invoice`: สร้างใบคืน draft ที่เลือก invoice + `posting_date` (เขียนข้อมูล)
6. `06 Get Return Detail`: header ต้องมี `externalInvoiceDocNum`, `postingDate`, `externalInvoiceDate`, `externalInvoiceTotal`
7. `07 Reject External Invoice With Ref`: เลือก invoice พร้อม `document_ref2` ต้องได้ 422
8. `08 Delete Return Draft`: ลบ draft ของขั้น 05

ขั้น 05–08 เขียนข้อมูล: ใช้บน Dev ได้ บน Crossmax-main ต้องได้รับอนุญาตก่อน

```bash
npx @usebruno/cli@2 run prime-oms-backend/Return-External-Invoice --env Dev --env-var token=<JWT> --env-var customerCode=<code>
```
