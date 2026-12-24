# Adjustment Multiple Line: แยกใบเพิ่ม/ลด

รันทั้งโฟลเดอร์ตามลำดับ (แต่ละ request ใช้ค่าจากตัวก่อนหน้า) **เขียนข้อมูลจริง ใช้กับ Dev เท่านั้น**

```bash
npx @usebruno/cli@2 run Adjustment-Split --env Dev --env-var token="..."
```

- 01-02 สร้าง stock ด้วย batch ใหม่ · 03-07 ใบผสมถูกแยก และต้อง Confirm ใบลดก่อน · 08-10 Import แล้วยกเลิก · 11-14 Cycle Count (preview) · 15-16 ล้าง stock กลับเป็น 0 · 17 Import ที่ site ใน URL กับ header ขัดกัน (ไม่เขียนข้อมูล)
- ล้มกลางทาง: stock ของ batch `BRU-<เวลา>` ค้างอยู่ ให้ปรับเป็น 0 เอง
- สินค้าและ location ตั้งที่ `adj*` ใน environment
