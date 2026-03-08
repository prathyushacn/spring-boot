# Terraform AWS Instance

This module creates EC2 instance in AWS.


## Inputs

* project - (Required) string type, user must provide project name example: roboshop, expense, etc.
* environment - (Required) string type, user must provide environment ex. dev, uat, prod, etc.
* ami_id - (Required) String type, user must provide ami_id of the instance.
* instance_type - (optional) String type, default value is t3.micro. Users can override.
* sg_ids - (Required) list of string, users must provide list of security groups ids instance should have.
* tags - (optional) map type, user can provide the tags they want to have .

## output 

* instance_id - ID of the instance created
* public_id - Public Ip of the instance created 
* private_id - Private Ip of the instance created 