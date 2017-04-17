# After login  

### mysql image
**pull image**  
`docker pull mysql`  
  
**run in container**  
mydb --> container name  
`docker run -d --name mydb \`  
`-p 3306:3306 \`  
`-e MYSQL_ROOT_PASSWORD=123456 \`  
`-e MYSQL_DATABASE=demo \`  
`mysql:latest`  

  
###