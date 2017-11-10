## version 1 (accomplished at 2017.11.08)

Architecture: JSoup+MySQL+Spring micro services

- crawl data from websites (JSoup)
- store them into DB (MySQL)
- generate excel report (Apache POI)
- send email to recipient.(Gmail OAuth2)

## version 2

Change architecture to: Hadoop+Hbase+Redis+Kafka+ELK
- HBase (Store Data)
- ELK (Query)
- Redis (store ES index)