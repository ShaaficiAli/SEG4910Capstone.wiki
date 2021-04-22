#DNS Server set up
Our DNS server was set up using two tools. AWS ec2 instance and freenom.com a free public DNS resolvers.

## AWS ec2 instance setup:
An AWS ec2 instance is a virtual server available at https://aws.amazon.com/

###Step 1: create the ec2 instance
We first created an ec2 instance using the following setting:
1. A t2.micro machine was selected as it was free tier,
2. The operating system is Linux
3. The VPC selected was vpc-8a6feae1

### Step 2:security group
Once the ec2 instance is running it is important for our instance to actually be reachable from
the internet. We created a security group in AWS and associated that security group 
with our ec2-instance. This security group has two settings




