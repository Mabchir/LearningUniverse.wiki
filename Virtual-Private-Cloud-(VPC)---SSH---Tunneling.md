## Why are we using VPC? 
Basically all our servers used to live in the Bolder offices (development servers not production)and AWS changed
their infrastructure to VPC - so we migrated all of our environment to the cloud. 
Saga has 3 VPCs that cannot really see each other's internal Machines. 
- VPC for production (hosting everything that the customers interact with)
- VPC for development 
- VPC for testing 

## Database vs Database instance 
A database instance is a set of (virtual) hosts to different databases. A database instance can host different databases

## Where to find the database hosts information 
- sql = sql.yaml file 
- mongo = mongo.yaml file 

## what is gpg ? 
It's a type of encryption known as symetric encryption 

## What's the point of creating a tunnel to access the dbs in the virtual machine?

1. Each Virtual Machine (i.e mbchir-vm) has a set of applications that can be accessed through a specific port 
2. to access those applications there are two options: 
 * Connect to the virtual machine and run internal commands to access the application 
 * Create a tunnel linking directly to the relevant port on the VM 

The script is meant to adopt the second method and create a tunnel to the db application within the VM 

This diagram shows how things are linked: 

![Diagram](./images/diagram.png)
