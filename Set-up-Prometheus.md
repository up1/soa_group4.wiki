# :space_invader:How to set up Prometheus:space_invader:

1. Download file Prometheus ที่ [https://prometheus.io/download](https://prometheus.io/download)
2. ทำการแตกไฟล์ในโฟลเดอร์ที่ต้องการ โดยไม่ต้องทำการรันไฟล์หรือติดตั้งอะไรทั้งสิ้น
3. ทำการเพิ่มโค้ดด้านล่างนี้ในไฟล์ pom.xml
   ```
   <dependency>
      <groupId>com.moelholm</groupId>
      <artifactId>prometheus-spring-boot-starter</artifactId>
      <version>1.0.1</version>
   </dependency>
   ```
4. 