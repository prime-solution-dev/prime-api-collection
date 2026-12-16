# Basket-Size

ทดสอบ field `is_split_product_group` ของ basket size (warehouse-core)

ลำดับรัน (ตัวเลขในวงเล็บ = seq): **Create (2) -> Update (3) -> Get (1)** แล้วแยกรัน Cal-Cart (4)

1. `Create Basket Size (split PG09)` — สร้างด้วย `is_split_product_group: true` เก็บ `basketSizeId` / `basketSizeCode` ลง runtime var
2. `Update Basket Size (split PG09)` — สลับเป็น `false` ด้วย `basketSizeId`
3. `Get Basket Sizes` — กรองด้วย `basketSizeCode` (ถ้ามี) แล้วเช็กว่ามี key `is_split_product_group`
4. `Cal-Cart-Outbound-PG09` — คำนวณตะกร้า outbound จาก `pickingCode` (ตั้งใน env) ตรวจว่าไม่ปน PG09 ในตะกร้าเดียว; ตั้ง PG09 ของสินค้าก่อนด้วย `prime-wms-product-core/Product-Group/Upsert-Product-PG09`

ก่อนรัน: DB `prime_wms_warehouse` ต้องมี migration `20261216120000_add_is_split_product_group_to_basket_size.sql`

Create/Update เขียนข้อมูลจริง (customer_code / ship_to_code ขึ้นต้น `QA-SPLIT-`) — runtime var ใช้ข้าม request ได้เฉพาะรันใน session เดียวกัน (Bruno app, หรือ `bru run <folder>`)
