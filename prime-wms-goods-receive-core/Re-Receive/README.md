# Re-Receive

ลำดับรัน: `Preview` -> `Create` (mode PLAN) -> `Preview` ซ้ำ (available_qty ลดลง)

- ตั้ง `receiveCode` ใน environment (GR ที่ COMPLETED, `document_ref_type='IB'` และมียอดคืนจาก GI)
- ส่ง token ผ่าน `--env-var token=...` (ห้ามเก็บ token ในไฟล์)
- `Create` เขียนข้อมูลจริง ใช้บน Dev เท่านั้น
- Dev ทดสอบแล้ว: `EGR2607-2433246` returned_qty 50
