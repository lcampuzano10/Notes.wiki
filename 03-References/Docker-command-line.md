# 🐳 Docker CLI Reference

Commands for building images, running containers, and running SQL Server, MongoDB, and MySQL in Docker.

---

## General Docker Commands

```bash
# Build an image from the current directory
docker build -t <AppName> .

# Run a container (basic)
docker run <AppName>

# Run with HTTP and HTTPS port mapping
docker run -p 8080:80 -p 8081:443 <AppName>

# Run with full environment and certificate volume mounts (Windows)
docker run -p 8080:80 -p 8081:443 \
  -e ASPNETCORE_URLS="https://+;http://+" \
  -e ASPNETCORE_HTTPS_PORT=8081 \
  -e ASPNETCORE_ENVIRONMENT=Development \
  -v $env:APPDATA\microsoft\UserSecrets\:/root/.microsoft/usersecrets \
  -v $env:USERPROFILE\.aspnet\https:/root/.aspnet/https/ \
  <AppName>

# List running containers
docker ps

# Stop / start a container
docker stop <containerId>
docker start <containerId>

# Start all services defined in docker-compose.yml
docker-compose up --build
```

> **Flag reference:** `-p` = port mapping · `-e` = environment variable · `-v` = volume (host path → container path)

---

## 🗄️ SQL Server

```bash
# Pull the image
docker pull mcr.microsoft.com/mssql/server:2019-latest

# Run SQL Server
docker run \
  -e "ACCEPT_EULA=Y" \
  -e "SA_PASSWORD=<YourStrong@Passw0rd>" \
  -p 1433:1433 \
  --name sql1 -h sql1 \
  -d mcr.microsoft.com/mssql/server:2019-latest

# Create a named volume for data persistence
docker volume create sql-data

# Open an interactive bash session
docker exec -it sql1 bash -l

# Connect via sqlcmd inside the container
docker exec -it sql1 /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "<YourStrong@Passw0rd>"

# Connect from outside the container
sqlcmd -S <ip_address>,1433 -U SA -P "<YourStrong@Passw0rd>"
```

**VS Code connection settings:**

| Field          | Value                |
| -------------- | -------------------- |
| Server         | `localhost,1433`     |
| Authentication | SQL Login            |
| Username       | `sa`                 |
| Password       | *(your SA password)* |
| Display name   | `SQLDocker`          |

**Create a SQL login:**

```sql
CREATE LOGIN MyLogin WITH PASSWORD = '<YourStrong@Passw0rd>';
```

---

## 🍃 MongoDB

```bash
# Pull the image
docker pull mongo

# First run — with persistent volume and authentication
docker run -d --rm \
  --name mymongo \
  -p 27017:27017 \
  -v mongodbdata:/data/db \
  -e MONGO_INITDB_ROOT_USERNAME=mongoadmin \
  -e MONGO_INITDB_ROOT_PASSWORD=<YourStrong@Passw0rd> \
  mongo

# Enter interactive bash (Git Bash — prefix with winpty)
winpty docker exec -it mymongo bash

# Login with authentication
docker exec -it mymongo mongo -u mongoadmin -p <YourStrong@Passw0rd>

# Connection string
# mongodb://mongoadmin:<password>@localhost:27017/?authSource=admin&readPreference=primary&ssl=false
```

**Common MongoDB shell commands:**

```js
show dbs         // list all databases
show collections // list collections in the current database
db.<collection>.find().pretty()  // find all documents (formatted)
```

**Docker networking (multi-container setup):**

```bash
# Create a shared network
docker network create net5tutorial

# Run MongoDB on the network
docker run -d --rm --name mymongo -p 27017:27017 \
  -v mongodbdata:/data/db \
  -e MONGO_INITDB_ROOT_USERNAME=mongoadmin \
  -e MONGO_INITDB_ROOT_PASSWORD=<YourStrong@Passw0rd> \
  --network=net5tutorial mongo

# Run your app container on the same network
winpty docker run -it --rm -p 8080:80 \
  -e MongoDbSettings:Host=mongo \
  -e MongoDbSettings:Password=<YourStrong@Passw0rd> \
  --network=net5tutorial catalog:v1
```

**Volume management:**

```bash
docker volume ls               # list all volumes
docker volume rm mongodbdata   # delete a volume (data loss!)
docker stop mymongo            # stop the container
```

---

## 🐬 MySQL

```bash
# Pull the image
docker pull mysql/mysql-server:latest

# Run with custom root password and data volume
docker run --name my_sql \
  --env="MYSQL_ROOT_PASSWORD=<YourStrong@Passw0rd>" \
  -p 33061:3306 \
  -v data:/var/lib/mysql \
  -d mysql/mysql-server:latest

# Enter bash inside the container (Git Bash)
winpty docker exec -it my_sql bash

# Login to MySQL
mysql -uroot -p

# Change the root password (after first login)
ALTER USER 'root'@'localhost' IDENTIFIED BY '<NewPassword>';

# Allow external connections (required for MySQL Workbench)
UPDATE mysql.user SET host = '%' WHERE user = 'root';
# Then restart the container
```

**Container lifecycle:**

```bash
docker stop    my_sql
docker start   my_sql
docker restart my_sql
docker rm      my_sql
```

> 📖 Reference: https://hub.docker.com/_/mysql

---

## 🐳 Docker Hub — Push & Pull

```bash
# Login
docker login --username=<username>

# Tag the image for Docker Hub
docker tag catalog:v1 <dockerId>/catalog:v1

# Push
docker push <dockerId>/catalog:v1

# Pull and run directly from Hub
winpty docker run -it --rm -p 8080:80 \
  -e MongoDbSettings:Host=mongo \
  -e MongoDbSettings:Password=<YourStrong@Passw0rd> \
  --network=net5tutorial <dockerId>/catalog:v1

# Remove a local image
docker rmi <imageName>

# Logout
docker logout
```

---

**← [Home](Home)** | **[Git Commands →](Git-Commands)**


<!-- Docker CLI

Docker commands
* Create and Build docker
- docker build -t(tag/name) <NameOfApplication> . (build context)
* Run Docker
- docker run <NameOfApplication> (will give you an error)
- docker run -p 8080:80 <NameOfApplication> (runs only http)
- docker run -p 8080:80 -p 8081:443 <NameOfApplication> (runs http and https, but it doesn't show yet the https)
* Full Path
- docker run -p 8080:80 -p 8081:443 -e ASPNETCORE_URLS="https://+;http://+" -e ASPNETCORE_HTTPS_PORT=8081 -e ASPNETCORE_ENVIRONMENT=Development -v $env:APPDATA\microsoft\UserSecrets\:/root/.microsoft/usersecrets -v $env:USERPROFILE\.aspnet\https:/root/.aspnet/https/ weatherapi
* To See the docker process or container
- docker ps
* To stop the docker container
- docker stop <containerId>
* To Start the docker container
- docker start <containerId>
* To Use the docker compose to start the container
- docker-compose up --build (All need to be stopped

/////
pass to docker run
-p : port
-e : enviroment
-v : Volume in docker is the physical mapping from the container to the local part of the file system

============================================================================================================
****** SQL Server
* Download SQL Server Images
- docker pull mcr.microsoft.com/mssql/server
* 2019-latest
- docker pull mcr.microsoft.com/mssql/server:2019-latest

* Run Docker
Parameter	Description
-e 		"ACCEPT_EULA=Y"	Set the ACCEPT_EULA variable to any value to confirm your acceptance of the End-User Licensing Agreement. Required setting for the SQL Server image.
-e 		"SA_PASSWORD=<YourStrong@Passw0rd>"	Specify your own strong password that is at least 8 characters and meets the SQL Server password requirements. Required setting for the SQL Server image.
-p 1433:1433	Map a TCP port on the host environment (first value) with a TCP port in the container (second value). In this example, SQL Server is listening on TCP 1433 in the container and this is exposed to the port, 1433, on the host.
--name sql1	Specify a custom name for the container rather than a randomly generated one. If you run more than one container, you cannot reuse this same name.
-h sql1		Used to explicitly set the container hostname, if you don't specify it, it defaults to the container ID which is a randomly generated system GUID.
***

mcr.microsoft.com/mssql/server:2019-latest	The SQL Server 2019 Ubuntu Linux container image.

- docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=<YourStrong@Passw0rd>" -p 1433:1433 --name sql1 -h sql1 -d mcr.microsoft.com/mssql/server:2019-latest

* Create persistence of data in your container you’ll need to mount a volume.
- docker volume create sql-data

** Maybe
docker run -d -p 1433:1433 --name mySQLDb -v sql-data -e attach_dbs="[{'dbName':'MyDb','dbFiles':['C:\\temp\\mydb.mdf','C:\\temp\\mydb_log.ldf']}]" -e "SA_PASSWORD=<YourStrong@Passw0rd>" -e ACCEPT_EULA=Y -d mcr.microsoft.com/mssql/server:2019-latest

* Run SQL Command on CLI
docker exec -it mySQLDb bash -l

* Connect to SQL Server
- docker exec -it mySQLDb /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "<YourNewStrong@Passw0rd>"

* Connect from outside the container
- sqlcmd -S <ip_address>,1433 -U SA -P "<YourNewStrong@Passw0rd>"

* Connect using Visual Studio Code
Connection server: localhost,1433
Database: (Optional)
Authentication Type: SQL Login
Username: sa
Password: <YourStrong@Passw0rd>
Save Password: Yes
Displayname: SQLDocker

**Create Login/User Script
CREATE LOGIN MyLogin WITH PASSWORD = '<YourStrong@Passw0rd>';


============================================================================================================
****** MongoDB 
* Download Mongodb
- docker pull mongo

* Find Docker images
- docker images

* To run mongodb on docker for first time
-d: detach --rm: delete cache --name: name of the package -p: portExternal:portInternal -v: volume name, don't lose data :(location) name of the docker Image
- docker run -d --rm --name mymongo -p 27017:27017 -v mongodbdata:/data/db mongo

*To Run mondodb after created
- docker run -d --rm --name mymongo

* See active running processes
- docker ps

* To go into the mongo docker in gitbash
- winpty docker exec -it mymongo bash

* To start the MongoDB by defining host and port from external
- mongo -host localhost -port 27017

* Show all databases on mongodb
- show dbs

*Show all collections on mongodb
- show collections

* Create Compose (use this link) 
- https://www.bmc.com/blogs/mongodb-docker-container/
and this link:
- https://hub.docker.com/_/mongo

*To Run The docker-compose.yaml (can be other name?)
docker-compose up -d

* docker-compose.yaml already create on
- Visual Studio\VSCode\Docker_Compose

* Find all documents(tables) in mongodb
- db.(collectionName).find().pretty() --- pretty() : will make it on a json format for better reading

* Stop running container
- docker stop mymongo

* Find Volume
- docker volume ls

* Delete Volume
- docker volume rm mongodbdata (name of volume)

//NOTE: Change Password without '#'
* restart or new container with new volume with authentication
-e: environment
- docker run -d --rm --name mymongo -p 27017:27017 -v mongodbdata:/data/db -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=<YourStrong@Passw0rd> mongo

* To Login with password after creatung auth
- docker exec -it mongodb mongo -u mongoadmin -p <YourStrong@Passw0rd>

* ConnectionString:
- mongodb://mongoadmin:<YourStrong@Passw0rd>@localhost:27017/?authSource=admin&readPreference=primary&ssl=false

*Build a Docker Image from dockerfile
-t: tag (name container: tag) . (current directory)
- docker build -t catalog:v1 .

* Create a Docker Network so all dockers can talk each other, (system with database)
- docker network create "NameOfNetwork" 
- docker network create net5tutorial

*Check list of docker network
- docker network ls

*Run a container with a network
- docker run -d --rm --name mymongo -p 27017:27017 -v mongodbdata:/data/db -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=<YourStrong@Passw0rd> --network=net5tutorial mongo

*Run the Catalog container
-it: interactive --rm: remove after done -p: port 8080(outside):80(inside) -e: environment parameters --network
- winpty docker run -it --rm -p 8080:80 -e MongoDbSettings:Host=mongo -e MongoDbSettings:Password=<YourStrong@Passw0rd> --network=net5tutorial catalog:v1
- winpty issue in gitbash when using -it with docker: Add winpty before docker

* Login into Docker Hub (once account is created)
- docker login --username=<username> ; hit Enter
	Password: <type or copy the password>

* Renaming tag for docker hub
- docker tag currenttag nameonHub
- docker tag catalog:v1 dockerId/catalog:v1

* Push the image to docker hub
- docker push dockerid/catalog:v1

* Remove image from docker
- docker rmi "nameOfImage"

* Log Out from Docker Hub
- docker logout

* Pull the image from Docker Hub
- docker pull "image"

* Pull it and run it automatically
- winpty docker run -it --rm -p 8080:80 -e MongoDbSettings:Host=mongo -e MongoDbSettings:Password=<YourStrong@Passw0rd> --network=net5tutorial dockerId/catalog:v1

docker tag local-image:tagname new-repo:tagname
docker push new-repo:tagname
============================================================================================================
MySql in Docker

* Download MySQL
- docker pull mysql/mysql-server:latest

* To run mysql on docker with port
- docker run --rm --name=my_sql -p 3306:3306 -d mysql/mysql-server:latest

* To run mysql on docker with port and data volumen location
- docker run --rm --name=my_sql -p 3306:3306 -v datadata:/var/lib/mysql -d mysql/mysql-server:latest

* Find the autocreated password:
- Go to [Entrypoint] GENERATED ROOT PASSWORD: <YourStrong@Passw0rd>.  (This can be cahnged everytime running a new container)

* To go into MySQL using bash
- winpty docker exec -it my_sql bash

* To login with password generated
- mysql -uroot -p

* Type the generated password

* Change password
- ALTER USER 'root'@'localhost' IDENTIFIED BY '<YourStrong@Passw0rd>';
-----------------------------------------------------------
* To run mysql on docker with changing password
- docker run --rm --name=my_sql --env="MYSQL_ROOT_PASSWORD=<YourStrong@Passw0rd>" -p 33061:3306 -v data:/var/lib/mysql -d mysql/mysql-server:latest

* To go into MySQL using bash
- winpty docker exec -it my_sql bash

* To login with password generated
- mysql -uroot -p

* To run without remove cached
- docker run --name=my_sql --env="MYSQL_ROOT_PASSWORD=<YourStrong@Passw0rd>" -p 33061:3306 -v data:/var/lib/mysql -d mysql/mysql-server:latest
-----------------------------------------------------------
TO CONNNECT FROM MySQL Workbench (change this one time after creating the container)
* Find Host inside mysql
- select host, user from mysql.user;

* To change Host access
- update mysql.user set host = '%' where user='root';

* Then Restart

Link: https://stackoverflow.com/questions/33827342/how-to-connect-mysql-workbench-to-running-mysql-inside-docker
------------------------------------------------------------

* To Stop MySQL Container
- docker stop my_sql

To start MySQL Container
- docker start my_sql

to Restart MySQL Container
- docker restart my_sql

To Remove MySQL Container
- docker rm my_sql

LINK: https://hub.docker.com/_/mysql

============================================================================================================ -->
