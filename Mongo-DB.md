# MongoDB

- https://docs.mongodb.com/manual/

Run mongo shell :

```bash
$ bin/mongo --host localhost --port 27011
MongoDB shell version v3.6.2
connecting to: mongodb://localhost:27011/
MongoDB server version: 3.6.2
Server has startup warnings:
2018-01-31T17:54:12.021+0900 I CONTROL  [main]
2018-01-31T17:54:12.021+0900 I CONTROL  [main] ** WARNING: Access control is not enabled for the database.
2018-01-31T17:54:12.021+0900 I CONTROL  [main] **          Read and write access to data and configuration is unrestricted.
2018-01-31T17:54:12.021+0900 I CONTROL  [main]
>
```

show databases :

```
> db
test
> show dbs
admin   0.000GB
config  0.002GB
test    0.000GB
mydb    0.434GB
```

select database :

```
> use mydb
switched to db mydb
```

insert documents and create `inventory` collection if not exists (MongoDB also creates the database when you first store data) :

```
> db.inventory.insertMany([
   // MongoDB adds the _id field with an ObjectId if _id is not present
   { item: "journal", qty: 25, status: "A",
       size: { h: 14, w: 21, uom: "cm" }, tags: [ "blank", "red" ] },
   { item: "notebook", qty: 50, status: "A",
       size: { h: 8.5, w: 11, uom: "in" }, tags: [ "red", "blank" ] },
   { item: "paper", qty: 100, status: "D",
       size: { h: 8.5, w: 11, uom: "in" }, tags: [ "red", "blank", "plain" ] },
   { item: "planner", qty: 75, status: "D",
       size: { h: 22.85, w: 30, uom: "cm" }, tags: [ "blank", "red" ] },
   { item: "postcard", qty: 45, status: "A",
       size: { h: 10, w: 15.25, uom: "cm" }, tags: [ "blue" ] }
]);
{
    "acknowledged" : true,
    "insertedIds" : [
        ObjectId("5ad85045372b4504b0a1c46f"),
        ObjectId("5ad85045372b4504b0a1c470"),
        ObjectId("5ad85045372b4504b0a1c471"),
        ObjectId("5ad85045372b4504b0a1c472"),
        ObjectId("5ad85045372b4504b0a1c473")
    ]
}
> db.inventory.insertOne(
    { item: "diary", qty: 22, status: "A",
       size: { h: 14, w: 21, uom: "cm" }, tags: [ "blank", "red" ] }
);
{
    "acknowledged" : true,
    "insertedId" : ObjectId("5ad851e2372b4504b0a1c474")
}
```

show collections :

```
> show collections;
inventory
> db.getCollectionInfos()
[
    {
        "name" : "inventory",
        "type" : "collection",
        "options" : {

        },
        "info" : {
            "readOnly" : false,
            "uuid" : UUID("02530eca-aafe-48e2-be2b-971f19167512")
        },
        "idIndex" : {
            "v" : 2,
            "key" : {
                "_id" : 1
            },
            "name" : "_id_",
            "ns" : "test.inventory"
        }
    }
]
> db.getCollection("inventory")
test.inventory
```

find :

```
> db.inventory.find()
...
> db.getCollection("inventory").find()
...
> db.inventory.find( { status: "D" } )
...
> it
...
> db.inventory.find().pretty()
...
```

## Username and Password Authentication

Create user :

```
> db.createUser(
  {
    user: "myusername",
    pwd: "12345678",
    roles: [
       { role: "read", db: "inventory" },
       { role: "read", db: "products" },
       { role: "read", db: "sales" },
       { role: "readWrite", db: "accounts" }
    ]
  }
)
```

Access MongoDB :

```
bin/mongo --host db03 --port 27011 --username myusername
bin/mongo --host db03 --port 27011 --username myusername --password '12345678' --authenticationDatabase inventory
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

## Aggregation

documentation :

- https://docs.mongodb.com/manual/aggregation/
- https://docs.mongodb.com/manual/reference/operator/aggregation-pipeline/
- https://docs.mongodb.com/manual/reference/operator/aggregation/

```
db.inventory.aggregate([
    {
        $group : {
            _id: null,
            count : { $sum : 1 },
            avgLen : { $avg : "$length" },
            devLen : { $stdDevPop : "$length" },
            maxLen : { $max : "$length" },
            minLen : { $min : "$length" }
        }
    }
])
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

# References

- https://docs.mongodb.com
- https://docs.mongodb.com/manual/introduction
