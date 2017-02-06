## การจัดการฐานข้อมูลผ่าน cmd
1.) เมื่อเปิด cmd ขึ้นมาและทำการกำหนด path ไปที่ bin ของ mysql ในเครื่องแล้วก็ทำการตรวจสอบฐานข้อมูลว่าพร้อมหรือไม่ โดยการใส่ user, password และหมายพอร์ทของเครื่องนั้นๆด้วย

`mysql -uroot -proot --port 3077`

![](https://www.img.in.th/images/bb6340bbf78d4829490bad78bbaeb758.png)


2.) หากไม่เกิดปัญหาใดๆ ก็จะได้ตามรูป แสดงว่าฐานข้อมูลพร้อมใช้งานแล้ว

![](https://www.img.in.th/images/edaee230334cabcf0967f769895e0af2.png)


3.) ตรวจสอบฐานข้อมูลทั้งหมดโดยการใส่

`show databases;`

![](https://www.img.in.th/images/b78988ec37e52274b58d4ec347c2406e.png)

4.) cmd จะแสดงรายชื่อฐานข้อมูลทั้งหมด

![](https://www.img.in.th/images/f872e8eaf8fd2908987a98ad6f3b5721.png)

5.) หากต้องการสร้างฐานข้อมูลขึ้นมาใหม่ โดยใช้ชื่อว่า "bubu" พิมพ์

`create database bubu;`

![](https://www.img.in.th/images/72b491b8b326b6d9162f80b2ef56b6df.png)

6.) หากการสร้างสำเร็จจะได้ดังภาพ

![](https://www.img.in.th/images/d48bf2dc79c74782754709e9daeb4fff.png)

7.) ตรวจสอบฐานข้อมูลที่เพิ่งสร้าง โดยการใส่

`show databases;`

![](https://www.img.in.th/images/ba92acf0c056bee8918212053ba40896.png)

8.) ทำการเปลี่ยนเรียกใช้งานฐานข้อมูล "bubu" ป้อนคำสั่ง

`use bubu;`

![](https://www.img.in.th/images/e6ccd2c7d542468a87bc746a99d49beb.png)

9.) หากเปลี่ยนฐานข้อมูลเรียบร้อย cmd จะขึ้นว่า

![](https://www.img.in.th/images/06bf2207fc5f16ec7672edf137e74122.png)

10.) จากนั้นให้ฐานข้อมูลแสดงข้อมูลตารางทั้งหมด ป้อนคำสั่ง

`show tables;`

![](https://www.img.in.th/images/07708625e56c32e4dbb50897adc4ffaf.png)

11.) เนื่องจากไม่ได้มีการสร้างตารางใดๆในฐานข้อมูล cmd จึงแจ้งว่า

![](https://www.img.in.th/images/a79dea4f982f0ba1906bbc291e897ecf.png)

12.) การสร้างตาราง สมมติให้ชื่อว่า table1 ลงในฐานข้อมูล โดยป้อนคำสั่ง

`create table table1;`

![](https://www.img.in.th/images/c7b20914b22d5eab3f46d3ff7b213b0c.png)

13.) เมื่อคำสั่งผ่าน จะได้ดังภาพ

![](https://www.img.in.th/images/efc8649a75b0fa47f8b02557c2b5c2c7.png)

14.) แสดงข้อมูลตารางอีกครั้งเพื่อตรวจสอบตารางที่เพิ่งสร้าง โดยป้อนคำสั่ง

`show tables;`

![](https://www.img.in.th/images/ddbd2dc9c936e84744b82825ac76e1af.png)

[<<<Back](https://github.com/up1/soa_group4/wiki)