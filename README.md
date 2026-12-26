# MyAsset

เว็บแอปหน้าเดียว (`index.html`) สำหรับจดรายรับรายจ่าย ดูสรุปรายเดือนและรายปี และเก็บทะเบียนสินทรัพย์ หนี้สิน และกรมธรรม์ประกัน

- เปิดผ่าน Claude artifact: อ่านและเขียน Google Sheet ผ่าน connector ของผู้ใช้ รหัสชีตเก็บเป็นค่าตั้งส่วนตัวใน `data/users/<id>/settings` ฟิลด์ `sheet` (ประกาศ capabilities `mcp`, `db`, `user`, `downloads`)
- เปิดบน GitHub Pages: เข้าสู่ระบบด้วย Google แล้วเรียก Sheets API โดยตรง ใส่ OAuth Client ID ที่ `GOOGLE_CLIENT_ID` ใน `index.html` (เป็นค่าสาธารณะ ห้ามใส่ client secret) ใช้ได้กับชีตเดียว (`SHEET_ID`) และบัญชีเดียว (`OWNER` เป็นค่าแฮชของอีเมล)
- เปิดไฟล์ `index.html` ตรงๆ: ข้อมูลอยู่ใน localStorage ของเบราว์เซอร์นั้นเท่านั้น

ชีตต้องมีแท็บ `รายรับรายจ่าย` `สินทรัพย์` `ประกัน` และหัวตารางตรงกับ `TAB` ใน `index.html` แถวที่พิมพ์เองในชีตไม่ต้องใส่รหัส

ไฟล์สำรองมีข้อมูลการเงินจริง จึงไม่ควร commit

## ตั้งค่า GitHub Pages

1. ใน Google Cloud: เปิด Google Sheets API, ตั้ง Google Auth Platform แบบ External, เพิ่มผู้ใช้ใน Test users
2. สร้าง OAuth client แบบ Web application ใส่ Authorized JavaScript origins เป็น `https://<ชื่อผู้ใช้>.github.io` (ไม่มี path และไม่มี / ปิดท้าย)
3. ใส่ Client ID ใน `GOOGLE_CLIENT_ID` แล้วเปิด Settings, Pages, Deploy from a branch
