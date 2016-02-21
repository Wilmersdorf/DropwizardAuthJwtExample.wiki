This wiki page explains how to deploy to AWS Elastic Beanstalk with docker without using environment variables and without storing credentials in S3.

First, clone [this](https://github.com/Wilmersdorf/DropwizardAuthJwtExample.git) repository with git on your local machine.

Next, create a new AWS RDS MariaDB instance with database `daedb`. Fill it with seed data from `etc/mariadb/mariadb_delete_init_add_admin.sql`.

Change the `jwtSignatureSecret` in `daedocker.yml` to a new value that is at least 512bits or larger. Also, add `url`, `user` and `password` of the AWS RDS MariaDB instance to `daedocker.yml`. 

Download and install the [Docker Toolbox](https://www.docker.com/products/docker-toolbox).

Then, create a public repository username/dropwizard-auth-jwt-example on [Docker Hub](https://hub.docker.com/).

Open the command line, navigate to the main folder DropwizardAuthJwtExample, and build the fat jar with [gradle](gradle.org):
```
gradle clean shadowJar
```

Next, open the Docker Terminal and build the Docker image with the following command:
```
docker build -t username/dropwizard-auth-jwt-example --force-rm --no-cache .
```
Login to docker hub:
```
docker login --username=yourhubusername --email=youremail@company.com
```
Finally, upload the image:
```
docker push username/dropwizard-auth-jwt-example
```
The image can be deployed with the following steps:
- Change the username in `aws/Dockerrun.aws` to your Docker Hub username. Zip the file `Dockerrun.aws` as `docker.zip`.
- Create a new Elastic Beanstalk Web Server Environment.
- As `Predefined configuration` choose `Docker`, and as `Environment type` pick `Load balancing, auto scaling`.
- As `source` upload the previously created `docker.zip`.
- Start the application. 
- Once the application is started, look up the Group ID of its security group in the EC2 Dashboard. Go back to the RDS Dashboard, and add this `Group ID` to the Security Group of the MariaDB as a new Inbound Rule. It should look something like this (`type:` `MYSQL/Aurora`, `Protocol:` `TCP`, `Port Range:` `3306`, `Source:` `aa-bbbbbbbb (awseb-x-x-x-AWSEBSecurityGroup-x)`
- After adding the new inbound rule to the database security group, a redeployment from the `Application Versions` tab of the Elastic Beanstalk Application might be necessary. 

Download the example android app from [here](https://github.com/Wilmersdorf/DropwizardAuthJwtExampleApp). Change the url in the login screen to your environment url, it shoud look something like
```
http://xxx.eu-central-1.elasticbeanstalk.com
```
The admin user is admin@test.io and its pw is adminpw.

Note: The integration and unit tests can be run locally with
```
gradle test --rerun-tasks
```