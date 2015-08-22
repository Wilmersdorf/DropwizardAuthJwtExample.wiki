This wiki page explains how to deploy DropwizardAuthJwtExample to an amazon ec2 instance. Similar instructions apply for any linux system.    
- select your location, for example Frankfurt.
- create a new ec2 instance with `Ubuntu Server 14.04 LTS (HVM), SSD Volume Type - ami-5189a661`
- after the instance was created, select its security group. Go to actions / `Edit inbound rules`. Add a new `Custom TCP Rule` with Port Range set to 8080. Source should be kept at `anywhere`.  

SSH to your instance. Instructions for `putty` can be found [here](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html?console_help=true).
