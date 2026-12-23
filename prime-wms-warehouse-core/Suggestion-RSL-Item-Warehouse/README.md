# Suggestion RSL: คลังของ item (warehouse-core#150)

รันได้ทีละไฟล์ ไม่มีลำดับบังคับ อ่านอย่างเดียว (ไม่จอง stock)

```bash
npx @usebruno/cli@2 run Suggestion-RSL-Item-Warehouse --env Dev --env-var token=<token>
```

ข้อมูลที่ต้องมี (ค่าใน `environments/<Env>.bru`):

- `rslProductCode` มี stock ว่างใน `rslItemWarehouse` (น้อยกว่า `rslOverQty`) และในคลังอื่นของ site อีกอย่างน้อยหนึ่งคลัง ไม่ใช่ serial ไม่หมดอายุ
- `rslCustomerPick` มีคลัง pick = `rslCustomerPickWarehouse` ซึ่งไม่ใช่ `rslItemWarehouse`
- `rslCustomerNoPick` ไม่ตั้งคลัง pick
