# MongoDB

- https://docs.mongodb.com/manual/

Run mongo shell :

```
> bin/mongo --host localhost --port 27011
MongoDB shell version v3.6.2
connecting to: mongodb://localhost:27011/
MongoDB server version: 3.6.2
Server has startup warnings:
2018-01-31T17:54:12.021+0900 I CONTROL  [main]
2018-01-31T17:54:12.021+0900 I CONTROL  [main] ** WARNING: Access control is not enabled for the database.
2018-01-31T17:54:12.021+0900 I CONTROL  [main] **          Read and write access to data and configuration is unrestricted.
2018-01-31T17:54:12.021+0900 I CONTROL  [main]
mongos>
```

show databases :

```
mongos> db
test
mongos> show dbs
admin   0.000GB
config  0.002GB
test    0.000GB
mydb    0.434GB
```

select database

```
mongos> use mydb
switched to db mydb
```

show collections :

```
mongos> show collections;
mycollection01
mycollection02
mongos> db.getCollectionInfos()
[
    {
        "name" : "mycollection01",
        "type" : "collection",
        "options" : {

        },
        "info" : {
            "readOnly" : false,
            "uuid" : UUID("f4c5d042-65ac-4fbd-8d41-8a5bd218cb3f")
        },
        "idIndex" : {
            "v" : 2,
            "key" : {
                "_id" : 1
            },
            "name" : "_id_",
            "ns" : "mydb.mycollection01"
        }
    },
    {
        "name" : "mycollection02",
        "type" : "collection",
        "options" : {

        },
        "info" : {
            "readOnly" : false,
            "uuid" : UUID("vmek827c-vj339-dlvd-0db1-8a5bd28d9b0w")
        },
        "idIndex" : {
            "v" : 2,
            "key" : {
                "_id" : 1
            },
            "name" : "_id_",
            "ns" : "mydb.mycollection02"
        }
    }
]
```

find :

```
mongos> db.mycollection01.find()
...
mongos> db.mycollection01.find({"mykey": "mykeyvalue"})
...
mongos> it
...
```

## Username and Password Authentication

Create user :

```
> use reporting
> db.createUser(
  {
    user: "reportsUser",
    pwd: "12345678",
    roles: [
       { role: "read", db: "reporting" },
       { role: "read", db: "products" },
       { role: "read", db: "sales" },
       { role: "readWrite", db: "accounts" }
    ]
  }
)
```

Refer :

- [MongoDB Add Users](https://docs.mongodb.com/manual/tutorial/create-users)
- [MongoDB Role-Based Access Control](https://docs.mongodb.com/manual/core/authorization)
- [MongoDB Change Password](https://docs.mongodb.com/manual/reference/method/db.changeUserPassword)

## MongoDB Dump

```
mongodump -d <database_name> -o <directory_backup>
mongorestore -d <database_name> <directory_backup>
```

## MongoDB Docker

MongoDB :

```
docker run --name mongodb -p 27017:27017 -d mongo:3.6
docker exec -it mongodb mongo
```

MongoDB Data Directory : `-v /my/own/datadir:/data/db`

MongoDB Web :

```
docker run --name mongodb-web --link mongodb:mongo -p 28080:8081 -d mongo-express
```

## Miscellaneous

- [[pymongo]]