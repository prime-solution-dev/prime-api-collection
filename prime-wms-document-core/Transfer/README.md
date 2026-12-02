# Transfer (TR) บน document-core (Bruno)

รันตามลำดับ Create Transfer -> Update Init Transfer -> Update Transfers (เลือก env Dev; Update Init/Update Transfers ใช้ `trId` / `trCode` ที่ Create เก็บไว้ใน runtime var จึงต้องรันใน session เดียวกัน)

คำเตือน: Create Transfer จอง stock จริงบน env ที่ยิง (inventory_reserve PENDING) และ Update Transfers ยกเลิกใบทดสอบ; ใช้ Dev เท่านั้น UAT ถามก่อน production ห้าม

ตัวแปร env ที่ต้องตั้ง (Dev ตั้งค่าไว้แล้ว): `trCompanyCode` `trSiteCode` `trWarehouseCode` `trSrcLocation` `trDestLocation` `trProductCode` `trUnitCode` `trQty` `trQty2` `trAltUnit` `trStorageType`
src location ต้องมี stock ของ `trProductCode` >= `trQty`; `trAltUnit` ต้องเป็นหน่วยที่ product มี

```bash
cd prime-wms-document-core
npx @usebruno/cli@2 run "Transfer/Create Transfer.bru" "Transfer/Update Init Transfer.bru" "Transfer/Update Transfers.bru" --env Dev --bail
```

เลขจาก `Document-Registry/Generate Transfer Code.bru` ใช้ตัวนับเดียวกับ Create (ทดสอบเลขที่ gr ออกให้)

## เคสเพิ่ม (QA รอบ 1)
- `Create Transfer Multi` (3 ใบ), `Create Transfer Over Stock` (ใบที่ 3 เกิน stock ต้อง 500 + rollback; ใช้ stock ที่ zone ไม่อนุญาต negative: env `trLow*`), `Create Transfer Action Not X` (200 แต่ไม่บันทึก/ไม่จอง), `Create Transfer No Alt Unit` (500)
- item ต้องมี `"status": "PENDING"` (DB check constraint) และ Update Init ต้องมี `transfer_confirm` อย่างน้อย 1 รายการต่อ item ไม่งั้นไม่มีบรรทัดจอง
- gr: `prime-wms-goods-receive-core/Transfer/Create Transfer.bru`
