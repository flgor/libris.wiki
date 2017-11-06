# Installed
* java 1.8 installed
* mvn 3.5.2
* git 2.14.3
* MySql 8.0
* workbench installed using Octopi...

## Install Docker Manjaro
  *  https://manjaro-tutorial.blogspot.ro/2016/12/how-to-install-docker-on-manjaro-1610.html
  * sudo pacman -S docker
  * sudo sudo systemctl start docker
  * sudo systemctl status docker
  * sudo systemctl enable docker

## Install Docker Os X
  * brew cask install docker

## Install MySql in Docker
  * https://dev.mysql.com/doc/refman/5.7/en/docker-mysql-getting-started.html
  * sudo docker pull mysql/mysql-server:8.0
  * sudo docker run --name=mysql1 -d mysql/mysql-server:8.0
  * sudo docker ps
  * docker logs mysql1
  * sudo docker logs mysql1 2>&1 | grep GENERATED `[Entrypoint] GENERATED ROOT PASSWORD: .ySuxVuk4dIl4hyf(4Lud0pTyKaJ`
  * sudo docker exec -it mysql1 mysql -uroot -p
  * ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
  * GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'password';
  * sudo docker exec -it mysql1 bash
  * sudo docker restart/stop/start mysql1
  * sudo docker rm mysql1




  

