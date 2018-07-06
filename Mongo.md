# MongoDB
## Installation 
1. Download [Here](https://www.mongodb.com/download-center#community)
2. Open Terminal Window at bin 
```cd ~/Downloads/mongodb-osx-x86_64-4.0.0/bin```
3. Copy Files To Root
```sudo cp * /usr/local/bin```
4. Create Database Directory
```sudo mkdir -p /data/db```
5. Allow Normal User To Access
```chmod 777 /data``` Then ```chmod 777 /data/db```
6. Start Mongo Server
```mongod```
7. Run Mongo
```mongo```
8. Test
```db.test.insert({"test":"success"})```
If Success: ```WriteResult({ "nInserted" : 1 })``` would show up

## FAQ
[What is /usr/local/bin](https://unix.stackexchange.com/questions/4186/what-is-usr-local-bin)

[Understanding File Permissions: What Does “Chmod 777” Mean?](https://www.maketecheasier.com/file-permissions-what-does-chmod-777-means/)

## Note
[07/06/18] Mongo is my first time to try NoSql database: in the past, I would go for relational databases such as MySQL, PostgreSQL...MEAN stack JavaScript Developer is something I would like to learn, and I hope MongoDB would be a great start.