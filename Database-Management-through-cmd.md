## การจัดการฐานข้อมูลผ่าน cmd
1.) เมื่อเปิด cmd ขึ้นมาและทำการกำหนด path ไปที่ bin ของ mysql ในเครื่องแล้วก็ทำการตรวจสอบฐานข้อมูลว่าพร้อมหรือไม่ โดยการใส่ user, password และหมายพอร์ทของเครื่องนั้นๆด้วย

`mysql -uroot -proot --port 3077`

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/01%20For%20Check%20if%20Database%20is%20ready.png)


2.) หากไม่เกิดปัญหาใดๆ ก็จะได้ตามรูป แสดงว่าฐานข้อมูลพร้อมใช้งานแล้ว

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/02%20Database%20ready.png)


3.) ตรวจสอบฐานข้อมูลทั้งหมดโดยการใส่

`show databases;`

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/03%20showDB.png)

4.) cmd จะแสดงรายชื่อฐานข้อมูลทั้งหมด

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/04%20showDB%20result.png)

5.) หากต้องการสร้างฐานข้อมูลขึ้นมาใหม่ โดยใช้ชื่อว่า "bubu" พิมพ์

`create database bubu;`

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/05%20createDB.png)

6.) หากการสร้างสำเร็จจะได้ดังภาพ

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/06%20createDBok.png)

7.) ตรวจสอบฐานข้อมูลที่เพิ่งสร้าง โดยการใส่

`show databases;`

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/07%20showcreateDB.png)

8.) ทำการเปลี่ยนเรียกใช้งานฐานข้อมูล "bubu" ป้อนคำสั่ง

`use bubu;`

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/08%20useDB.png)

9.) หากเปลี่ยนฐานข้อมูลเรียบร้อย cmd จะขึ้นว่า

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/09%20useDBok.png)

10.) จากนั้นให้ฐานข้อมูลแสดงข้อมูลตารางทั้งหมด ป้อนคำสั่ง

`show tables;`

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/10%20showTable.png)

11.) เนื่องจากไม่ได้มีการสร้างตารางใดๆในฐานข้อมูล cmd จึงแจ้งว่า

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/11%20showTableEmpty.png)

12.) การสร้างตาราง สมมติให้ชื่อว่า table1 ลงในฐานข้อมูล โดยป้อนคำสั่ง

`create table table1;`

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/12%20createTable.png)

13.) เมื่อคำสั่งผ่าน จะได้ดังภาพ

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/13createTableok.png)

14.) แสดงข้อมูลตารางอีกครั้งเพื่อตรวจสอบตารางที่เพิ่งสร้าง โดยป้อนคำสั่ง

`show tables;`

![](https://github.com/up1/soa_group4/blob/master/Upload%20picture/14%20showTableok.png)