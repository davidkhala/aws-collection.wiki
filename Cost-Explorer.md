### EC2-others
To drill down, filter on the "EC2-Other" service, and group by "Usage Type Group"
- VPC
  - **Usage Type**: <Region>-TransitGateway-Hours
  - 
- NAT Gateway
  - `EC2: NAT Gateway - Data Processed`
  - `EC2: NAT Gateway - Running Hours`
  - NAT gateway is not free, once setup, it burns $1.56 per day per instance

- EBS
  - `EC2: EBS - Snapshots`
  - `EC2: EBS - SSD(gp*)`
- Data transfer
  - `EC2: Data Transfer - *`

- Load Balancers
  - `EC2: ELB - Running Hours`
- EC2 Credits
  - **Usage Type**: CPUCredits:t*


## Reference
- [Dig into your cost](https://aws.amazon.com/blogs/aws-cloud-financial-management/tips-and-tricks-for-exploring-your-data-in-aws-cost-explorer-part-2/)