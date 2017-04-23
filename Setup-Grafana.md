# :space_invader:How to setup Grafana:space_invader:

### :dvd: การติดตั้งและเชื่อมต่อกับ Prometheus
1. ทำการดาวน์โหลดไฟล์ Grafana จาก https://grafana.com/ มา
2. ทำการแตกไฟล์ไว้ในโฟลเดอร์ที่ต้องการ
3. จากนั้นเข้าไปในโฟลเดอร์ bin ให้ทำการรันไฟล์ grafana-server.exe
4. เข้าไปที่หน้า http://localhost:8080
5. หากยังไม่เคยเข้าใช้งานมาก่อนระบบจะให้ล็อคอิน ให้ใส่ username:admin password:admin
6. เมื่อเข้ามาให้ทำการคลิกที่ Logo มุมบนซ้ายมี และเข้าไปที่เมนู Data source
7. เมื่อเข้าไปแล้วให้ทำการตั้งค่า Type เป็น Prometheus และทำการตั้งค่า http เป็นที่อยู่ port 9090 ให้เรียบร้อย จากนั้นกด Add

### :chart_with_upwards_trend: การสร้าง Dashboard & Graph
1. คลิก Logo ที่มุมบนซ้าย
2. เลือกเมนู Dashboard
3. กดสร้าง Dashboard ใหม่
4. เลือกเมนู Graph
5. กดที่ Title > Edit เพื่อทำการเพิ่ม Graph ใหม่
6. ใน Tab Metrics ให้เราทำการใส่ส่วนที่จะ Monitoring จาก prometheus ลงไปในช่อง Query และทำการเซ็ทค่าอย่างอื่นตามต้องการ จากนั้นกด Add query
7. หากเป็นการ Monitor Service เราสามารถเช็คได้โดยการลองเรียก path นั้นที่หน้าเว็บ แล้วดูการเปลี่ยนแปลงของกราฟ