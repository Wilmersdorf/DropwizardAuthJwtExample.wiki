This wiki page explains how to deploy to AWS Elastic Beanstalk with docker.

First, clone [this](https://github.com/Wilmersdorf/DropwizardAuthJwtExample.git) repository with git on your local machine.

Next, create a new hosted MariaDB instance with AWS RDS and fill it with seed data from `etc/mariadb/mariadb_delete_init_add_admin.sql`.

Download and install the [Docker Toolbox](https://www.docker.com/products/docker-toolbox).

Then, create a public repository username/dropwizard-auth-jwt-example on [Docker Hub](https://hub.docker.com/).



Open the windows command line, navigate to the main folder DropwizardAuthJwtExample, and build the fat jar with [gradle](gradle.org):
```
gradle clean shadowJar
```

Next, open the Docker Terminal and build the Docker image with the following command:
```
docker build -t dropwizard-auth-jwt-example .
```
To see its `id`, type
```
docker images
```
To upload the image to Docker Hub, we need to tag it first:
```
docker tag [image-id] username/dropwizard-auth-jwt-example:latest
```
Login to docker hub:
```
docker login --username=yourhubusername --email=youremail@company.com
```
Finally, upload the image:
```
docker push username/dropwizard-auth-jwt-example
```

