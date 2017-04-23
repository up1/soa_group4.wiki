# :space_invader:How to set up Prometheus:space_invader:

1. Download file Prometheus ที่ [https://prometheus.io/download](https://prometheus.io/download)
2. ทำการเพิ่มโค้ดด้านล่างนี้ในไฟล์ pom.xml
   ```
   <dependency>
      <groupId>com.moelholm</groupId>
      <artifactId>prometheus-spring-boot-starter</artifactId>
      <version>1.0.1</version>
   </dependency>
   ```
3. ทำการแตกไฟล์ในโฟลเดอร์ที่ต้องการ โดยไม่ต้องทำการรันไฟล์หรือติดตั้งอะไรทั้งสิ้น
4. เข้าไปในโฟลเดอร์ที่เราทำการแตกไฟล์ไว้จะเจอไฟล์ที่ชื่อว่า prometheus.yml ให้ทำการเปิดด้วย sublime text
5. ตรงหัวข้อ scrape_configs: ให้เราทำการแก้โค้ดเป็นตามด้านล่างนี้
   ```
   scrape_configs:
      - job_name: 'user-service' //เราสามารถเปลี่ยนชื่อส่วนนี้ตาม service ของเราได้
         scrape_interval: 5s
         metrics_path: '/prometheus'
         static_configs:
            - targets: ['localhost:9001'] //พอร์ทที่ใช้ในการเชื่อมต่อให้แก้ให้เป็นพอร์ทเดียวกับ service เรา
   ```
6. ทำการรันไฟล์ prometheus.exe ขึ้นมา
7. จากนั้นทำการรัน service ที่เราต้องการ แล้วเข้าไปที่ http://localhost:9001/user-service/prometheus ถ้ารันผ่านจนเป็นหน้าเข้าดูกราฟก็เป็นอันว่าเสร็จเรียบร้อยค่า ปล.อย่าลืมเปลี่ยน path service และ port ให้ตรงตามของตัวเองนะคะ