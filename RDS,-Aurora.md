# RDS
## Deployment
Default: Single DB provision on EC2

Reliability Architecture
- you need to enable the Multi-AZ feature on your RDS instance and replicate it synchronously to a standby replica in another Availability Zone. (up to only 1 sync replica)
- put up 1 Read-only async replica in another Availability Zone
- Storage Auto Scaling, up to 64 TB (SQL server 16TB)



# Aurora 
[Compared to classic RDS](https://medium.com/awesome-cloud/aws-difference-between-amazon-aurora-and-amazon-rds-comparison-aws-aurora-vs-aws-rds-databases-60a69dbec41f)
- Up to 15 replica
- Aurora scales faster because 
  - A new replica can reuse the shared storage volume, can serve queries almost immediately. It doesn’t have to wait to replicate data from the other nodes. 
  - Aurora does some asynchronous cache replication between nodes, but nothing synchronous. This reduces the inter-node I/O

## serverless v2
Provision time over 8 minutes
![image](https://user-images.githubusercontent.com/7227589/167372470-248ad826-dfa5-4ccb-b775-234905a05242.png)
