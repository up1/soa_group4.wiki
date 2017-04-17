# หลังจาก login แล้ว

* ### mysql image
  **pull image**  
  `docker pull mysql`  
  
  **run in container**  
  mydb --> เปลี่ยนเป็นชื่อที่จะใช้ตั้งให้ container  
  MYSQL_ROOT_PASSWORD ตั้งให้ตรงกับในไฟล์ application.properties ด้วย  
  MYSQL_DATABASE=demo อันนี้ก็ด้วย  
  `docker run -d --name mydb \`  
  `-p 3306:3306 \`  
  `-e MYSQL_ROOT_PASSWORD=123456 \`  
  `-e MYSQL_DATABASE=demo \`  
  `mysql:latest`  
  
* ### install jdk
  `apt-get install default-jdk`

  
###