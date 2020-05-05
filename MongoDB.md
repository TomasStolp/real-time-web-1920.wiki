## MongoDB
### Stream Changes
### Replica sets


#### Output of rs.status() command all the mongod instances are up and running locally

```JSON
{
        "set" : "rtw",
        "date" : ISODate("2020-05-05T16:45:44.098Z"),
        "myState" : 1,
        "term" : NumberLong(11),
        "syncingTo" : "",
        "syncSourceHost" : "",
        "syncSourceId" : -1,
        "heartbeatIntervalMillis" : NumberLong(2000),
        "optimes" : {
                "lastCommittedOpTime" : {
                        "ts" : Timestamp(1588697134, 1),
                        "t" : NumberLong(11)
                },
                "readConcernMajorityOpTime" : {
                        "ts" : Timestamp(1588697134, 1),
                        "t" : NumberLong(11)
                },
                "appliedOpTime" : {
                        "ts" : Timestamp(1588697134, 1),
                        "t" : NumberLong(11)
                },
                "durableOpTime" : {
                        "ts" : Timestamp(1588697134, 1),
                        "t" : NumberLong(11)
                }
        },
        "lastStableCheckpointTimestamp" : Timestamp(1588640204, 1),
        "members" : [
                {
                        "_id" : 0,
                        "name" : "localhost:27017",
                        "health" : 1,
                        "state" : 1,
                        "stateStr" : "PRIMARY",
                        "uptime" : 56881,
                        "optime" : {
                  ...................................................
                },
                {
                        "_id" : 1,
                        "name" : "localhost:27020",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 26,
                        "optime" : {
                  .........................................................
                },
                {
                        "_id" : 2,
                        "name" : "localhost:27021",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 9,
                        "optime" : {
                    ................................................................
                }
        ],
        "ok" : 1,
        "operationTime" : ....................
        "$clusterTime" : {
                "clusterTime" : Timestamp(1588697134, 1),
                "signature" : {
                        "hash" : ......................................
                        "keyId" : .....................................
                }
        }
}
```


There is much more information in there. I got some out. It's just to give an impression of how there are now 2 SECONDARY instances running and one PRIMARY. The PRIMARY does al the reading and writing now, the SECONDARIES listen to the oplog of the PRIMARY and in turn then update themselves from that information. Such a replica set is a common practice in live production enviroments because of it's nature to have a sort of a triangle of truth. When one goes down, there are at least two others as a fallback which still contain a source of truth and still have each other to validate that source of truth. 

There is even something called election. Which is basically whatever instance gets elected to be PRIMARY based on conditions. From what I learned about it now, is that in the most cases you don't want faith to handle that election, you want control over that yourself.

As of right now, I only want let the server connect to my primary instance. There's a practise of defining the SECONDARIES within the connection string as kind of a fallback. But I know the principle, I've learned a lot about it, and I think I already dived deep enough in this subject.



## Mongoose
### Schemas
### Discriminators
#### Users
#### Artists
#### Visitors

## Mongo Atlas 
* Fixes the replica problem with listening to change 