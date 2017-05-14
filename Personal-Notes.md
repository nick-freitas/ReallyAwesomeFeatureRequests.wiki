_NOTES FOR MYSELF FOR WHEN I FORGET SOMETHING LATER ON_

### Docker commands
* docker rmi $(docker images -q) [removes all images]
* docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=password mysql/mysql-server [start mysql server]
* docker build -t nickfrei/rafr . [build rafr]
* docker run --name rafr-container --link mysql-container:mysql nickfrei/rafr [start rafr with mysql]
* docker inspect -f '{{.Name}} - {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $(docker ps -aq)  [grab ips of all containers]

----------



* Why is this one repo again?
Project is forked from an existing repo so breaking it into 3 seperate would probably not end well?
* No client unit test?
There isnt anything we can test in the client service that isn't already covered in the integration test.