## API

* SSH into rafr api ec2 instance
* if not installed, install npm and mariadb client core
```
sudo apt install npm
sudo apt install  mariadb-client-core-10.0
```
* Replace env vars with proper values and run
```
export RAFR_DB_HOST=<DB_HOST>
export RAFR_DB_NAME=<DB_NAME>
export RAFR_DB_PASSWORD=<PASS>
export RAFR_DB_PORT=<PORT>
export RAFR_DB_USERNAME=<ROOT>

alias node=nodejs

vim package.json (modify node -> nodejs)

mkdir ReallyAwesomeFeatureRequests
cd ./ReallyAwesomeFeatureRequests

git init
git remote add -f origin https://github.com/nick-freitas/ReallyAwesomeFeatureRequests.git
git config core.sparseCheckout true
echo "API" >> .git/info/sparse-checkout
git pull origin master

cd ./API

mysql -u <username> -p<password> -h <rdsendpoint> < ./models/schema.sql

npm install

npm run generate-models

npm test

npm start
```