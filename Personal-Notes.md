* docker rmi $(docker images -q) [removes all images]
* docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=password -d mysql/mysql-server [start mysql server]
* docker run --name rafr-container --link mysql-container:mysql -d nickfrei/rafr [start rafr with mysql]
