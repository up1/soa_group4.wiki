
# เตรียม Database
ต้องทำการสร้าง Database สำหรับให้ service ใช้งาน โดยสามารถดูวิธีการสร้างได้จาก : [Database Management through cmd](https://github.com/up1/soa_group4/wiki/Database%20Management%20through%20cmd)  

#Run user-service ด้วย [Netbeans](https://netbeans.org/)
1. ดาวน์โหลด [user-service](https://github.com/up1/soa_group4)  
  
2. เปิดโปรแกรม Netbeans IDE  
  
3. กด `File` --> `Open Project... ` แล้วเลือกไปยังไฟล์ user-service ที่ดาวน์โหลดไว้
  
  ![](https://www.img.in.th/images/de3ea894176b859af3adb8cf94d761d1.png)  
  
4. เปิดไฟล์ `application.properties` เพื่อตั้งค่า Database ให้ตรงกับที่ได้สร้างเอาไว้  
  
  ![](https://www.img.in.th/images/a5517bd780a75d9054691b8d6811c896.png)  
  
5. Run Project โดยกดปุ่ม ![](https://www.img.in.th/images/9098b4682080e2e0dba04bb58c6b53a0.png)  
  
6. เปิด Browser  
  * ไปที่ [http://localhost:9001/user](http://localhost:9001/user) จะแสดงข้อมูลของ user id1  
  
    ![](https://www.img.in.th/images/4a7416a85d0c55808834400cc3b60f22.png)  
  
    สามารถเลือกแสดงข้อมูลได้โดยใส่ parameter เป็น id เช่น [http://localhost:9001/user?id=5](http://localhost:9001/user?id=5)  
    จะแสดงข้อมูลของ user id 5  
  
    ![](https://www.img.in.th/images/fa226d6fafd0032577e357e414c5006f.png)  
  
  * ไปที่ [http://localhost:9001/users](http://localhost:9001/users) จะแสดงข้อมูล page แรกที่มีข้อมูลทั้งหมด 10 user  
  
    ![](https://www.img.in.th/images/822efcbf33260c62f1db9ecfa051d3f2.png)  
  
    สามารถเลือกได้ว่าจะให้แสดง page ที่เท่าไหร่ และจำนวน item ต่อ page เท่าไหร่ โดยใส่ parameter page และ items  
    เช่น [http://localhost:9001/users?page=3&items=4](http://localhost:9001/users?page=3&items=4) 
   
    ![](https://www.img.in.th/images/16b52c553e6db362c1d2c908bf201ec3.png)  
  
[<<<Back](https://github.com/up1/soa_group4/wiki)