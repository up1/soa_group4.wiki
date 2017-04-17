## pom.xml
* เพิ่ม plugin เพื่อให้สร้างไฟล์ image ได้ (imageในที่นี้ไม่ใช่รูปแต่เป็นfileที่รันเป็นcontainerในdocker)
* ท้ายๆของไฟล์ จะอยู่ข้างใน `<plugins></plugins>` อีกทีนึง ดูดีๆ
* `<imageName></imageName>` ตรงนี้จะเป็นชื่อ image ที่ได้
```
<plugin>
	<groupId>com.spotify</groupId>
	<artifactId>docker-maven-plugin</artifactId>
	<version>0.4.13</version>
	<configuration>
		<imageName>image-service</imageName>
		<baseImage>java</baseImage>
		<entryPoint>["java", "-jar", "/${project.build.finalName}.jar"]</entryPoint>
		<resources>
			<resource>
				<targetPath>/</targetPath>
				<directory>${project.build.directory}</directory>
				<include>${project.build.finalName}.jar</include>
			</resource>
		</resources>
	</configuration>
</plugin>
```  
  
## application.properties
* แก้ datasource.url
* datasource.username 
* datasource.password แก้ให้ตรงกับบน docker ให้หมด