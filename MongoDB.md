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

## Import Data
### From JSON
When disconnected from mongod (not inside mongo shell: quit() to make sure)

```mongoimport --db <databasename> --collection <collectionname> --jsonArray --file <filename.json>```

[Example]:

```mongoimport --db testdatabase --collection testcollection --jsonArray --file test.json```

What will happen after successfully imported: 

**Terminal Return**
```
2018-07-06T11:54:17.872-0500	connected to: localhost
2018-07-06T11:54:17.944-0500	imported 1 document
```
**On Mongod Shell:**
```
2018-07-06T11:54:17.872-0500 I NETWORK  [listener] connection accepted from 127.0.0.1:60148 #6 (1 connection now open)
2018-07-06T11:54:17.874-0500 I STORAGE  [conn6] createCollection: databasename.collectionname with generated UUID: 
290a9b14-af4f-45a7-9c7d-b96075962638
2018-07-06T11:54:17.947-0500 I NETWORK  [conn6] end connection 127.0.0.1:60148 (0 connections now open)
```
## CRUD
### Connect
1. connect to mongo shell
`mongo`
2. switch to database
`use <databasename>`
[Example]: `use testdatabase`

3. `show collections`

### Find
`db.<collectionname>.find({})`
### Create
`db.<collectionname>.insert({})`
### Update
`db.<collectionname>.update({})`

`db.<collectionname>.update({},$addToSet{})`
### Remove
`db.<collectionname>.remoce({})`
### Remove Collection
`db.<collectionname>.drop()`
## FAQ
[What is /usr/local/bin](https://unix.stackexchange.com/questions/4186/what-is-usr-local-bin)

[Understanding File Permissions: What Does “Chmod 777” Mean?](https://www.maketecheasier.com/file-permissions-what-does-chmod-777-means/)

[mongo Shell Quick Reference](https://docs.mongodb.com/manual/reference/mongo-shell/)

## Connection with Node.js
Simple code [here](https://github.com/tianying0525/environment-setup/blob/master/mongodb/check_connection.js)

## Note
[07/06/18] Mongo is my first time to try NoSql database: in the past, I would go for relational databases such as MySQL, PostgreSQL...MEAN stack JavaScript Developer is something I would like to learn, and I hope MongoDB would be a great start.