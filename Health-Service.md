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

4. และสามารถเข้าดูสถิติตัววัดการประสิทธิภาพการทำงาน และการใช้ทรัพยากรของระบบจาก url : localhost:9001/metrics

   ```
   {
      mem: 351280,
      mem.free: 128095,
      processors: 8,
      instance.uptime: 195098,
      uptime: 197988,
      systemload.average: -1,
      heap.committed: 307200,
      heap.init: 131072,
      heap.used: 179104,
      heap: 1837056,
      nonheap.committed: 45088,
      nonheap.init: 2496,
      nonheap.used: 44088,
      nonheap: 0,
      threads.peak: 18,
      threads.daemon: 16,
      threads.totalStarted: 22,
      threads: 18,
      classes: 6352,
      classes.loaded: 6352,
      classes.unloaded: 0,
      gc.ps_scavenge.count: 6,
      gc.ps_scavenge.time: 125,
      gc.ps_marksweep.count: 1,
      gc.ps_marksweep.time: 33,
      httpsessions.max: -1,
      httpsessions.active: 0,
      datasource.primary.active: 0,
      datasource.primary.usage: 0,
      gauge.response.health: 64,
      gauge.response.info: 27,
      gauge.response.star-star.favicon.ico: 9,
      counter.status.200.star-star.favicon.ico: 1,
      counter.status.200.info: 1,
      counter.status.200.health: 1
   }
   ```