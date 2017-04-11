# How to Check Health Service

การทำการเช็คข้อมูลสุขภาพของ Service สามารถทำได้ตามนี้

1. Download User-service ขึ้นมา (ตัวอย่าง service ที่ต้องการเช็ค)

2. ทำการเพิ่มโค้ดนี้เข้าไปในไฟล์ pom.xml

   ```
   <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
   </dependency>
   ```

3. เข้าดูข้อมูลได้จาก url : localhost:9001/health ซึ่งจะมีบอกข้อมูลตามนี้

   ```
   {
      status: "UP",
      diskSpace: {
         status: "UP",
         total: 524180639744,
         free: 145516666880,
         threshold: 10485760
      },
      db: {
         status: "UP",
         database: "MySQL",
         hello: 1
      }
   }
   ```
