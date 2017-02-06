1. ดาวน์โหลด demo service ที่ : [Service](https://github.com/up1/demo-service.git) 
   
2. Extract file  
3. เปิด CMD และเปลี่ยน directory ไปที่ไฟล์ที่ extract ไว้  

    ```
    cd demo-service
    cd user-service
    ```

4. Build package MVN  
    การ build ต้องมีไฟล์ pom.xml ซึ่งเป้นไฟล์ที่เก็บข้อมูลทั้งหมดของ marven เอาไว้  
    ![](https://www.img.in.th/images/d6c7bc6096cd366c26678e834dba327b.png)  
    ![](https://www.img.in.th/images/3c0bd8e27c657c6e49cdccf9465213f8.png)
    โดยไฟล์ pom.xml จะถูกเขียนอยู่ในภาษา XML ที่จะทำหน้าที่กำหนดค่าของทั้งโปรเจค  
    เช่น ชื่อโปรเจค , ชนิดของไฟล์ที่ Build, Version ของ Java , Library ทางเลือก เป็นต้น  

    พิมพ์  

    ```
    mvn clean package
    ```

    ในการ Build ครั้งแรก MVN จะดาวน์โหลด plugin packages ทั้งหมดจาก server อาจใช้เวลาสักครู่  
    ![](https://www.img.in.th/images/1170352f0f3ae25325e0f2bc4f8c49c6.png)  
  
    เมื่อเสร็จแล้วจะมีโฟลเดอร์ target เพิ่มขึ้นมา  
    ![](https://www.img.in.th/images/8dc64fdbee2c27fced76888b83035244.png)  
    *ปล. `mvn clean` ใช้เพื่อยกเลิกสิ่งที่เคยทำไว้ก่อนหน้าของ MVN (ลบโฟลเดอร์ target)  
5. Run service  
    ในโฟลเดอร์ target จะมีไฟล์ .jar ที่สามารถใช้เพื่อรัน service ได้  
    โดยชื่อไฟล์จะเป็นชื่อเดียวกันกับชื่อโฟลเดอร์ที่ทำการคอมไพล์ ในที่นี้คือ user-service.jar  
    แล้ว Spting boot จะถูกรันขึ้นมา  

    ```
    java -jar [file directory&name].jar
    ```

    ![](https://www.img.in.th/images/6f3bba8be247ffe422045c3ecf09ba6f.png)  
6. ทดลงใช้งาน service โดยไปที่
    [http://localhost:9001/user](http://localhost:9001/user)  จะเห็นว่ามีข้อมูลแสดงขึ้นมา  
    ![](https://www.img.in.th/images/2077fbd28298a25eabd4836bd87c1359.png)  
    port ที่จะใช้งานสามารถแก้ไขได้ในไฟล์ **application.properties**  
    ที่ **\demo-service-master\user-service\src\main\resources**  
    ![](https://www.img.in.th/images/e0c8a1f7e928c03ae06f8ec1c8d1425e.png)



[<<<Back](https://github.com/up1/soa_group4/wiki)