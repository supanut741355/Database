OLTP = **O**n**L**ine **T**ransaction **P**rocessing

Postgres, MongoDB is good for **transactional** workloads
- Insert, Update, Delete
- Common used in system => E-commerce, Banking, Inventory management, CRM
- Data mining report, trend analysis
- commond used in data warehouse, BI 


Cloudsql **postgres** characteristic
- max storage 64 TB
- Point in time recovery (PITR) => allow to restore the database to any past state by using **write-ahead loggin**
- Read replicas => copy of primary / master database instance that help **destribute read operation** (balance the read workload)=> improve HA and Scalability

![main](./assets/cloudsql1.png)


**Limit read replica
- Read replica must be the same region of master
- Primary db replicate asynchronously -> so may be slight delay

![main2](./assets/cloudsql2.png)

![main3](./assets/cloudsql3.png)


HA and DR
- **Failover replicas** => ensure HA or DR
- Set up failover with **different region** from master or **different zone** with same region

![main4](./assets/cloudsql4.png)

![main5](./assets/cloudsql5.png)


Backup 
3 types
- Automatic backup -> Default: Daily backup, retain up to 7 days
- Manual backup -> Manual backup anytime and retain as long as needed
- Schedule export -> Export back up to GCS for long-term retention or compliance purpose


Proxy
- Secure method to **connect application to CloudSQL**
- Use **IAM-based authentication** to manage access -> allow to control user or service can connect to CloudSQL instance. = robust access management 
- Ensure encrypt connection between app and cloudsql instance
- Hides IP of cloud sql instance
- Service accounts, grant IAM permission (cloudsql.instance.connect) can be used

