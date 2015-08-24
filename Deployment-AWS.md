This wiki page explains how to deploy DropwizardAuthJwtExample to a linux-based amazon ec2 instance. In a production environment, the `jwtSignatureSecret` and database credentials in `dae.yml` need to be changed. `jwtSignatureSecret` is used to sign the auth tokens and must be 512 bits or larger for HS512. If `jwtSignatureSecret` is changed, then also the seed admin user in [mariadb_delete_init_add_admin.sql](https://github.com/Wilmersdorf/DropwizardAuthJwtExample/tree/master/etc/mariadb) needs to be changed.

To get started, log into the AWS console.
- Select your location, for example Frankfurt.
- Create a new ec2 instance with `Ubuntu Server 14.04 LTS (HVM), SSD Volume Type - ami-5189a661`
- After the instance was created, select its security group. Go to `Actions` / `Edit inbound rules`. Add a new `Custom TCP Rule` with `Port Range` set to `8080`. `Source` should be kept at `anywhere`.  
`SSH` with port `22` and `Source` `anywhere` needs to be kept unchanged.

SSH to your instance with `ubuntu@public_dns_name`. Instructions for `putty` can be found [here](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html?console_help=true).

Type `sudo su` to change to sudo mode.  

Install `git` via
```
apt-get install git
```

Install `gradle` via
```
add-apt-repository ppa:cwchien/gradle
apt-get update
apt-get install gradle
```

Install `java 8` via
```
echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee /etc/apt/sources.list.d/webupd8team-java.list
echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee -a /etc/apt/sources.list.d/webupd8team-java.list
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886
apt-get update
apt-get install oracle-java8-installer
apt-get install oracle-java8-set-default
```

Install `MariaDb` via (please remember the root password you set during install)
```
apt-get install software-properties-common
apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xcbcb082a1bb943db
add-apt-repository 'deb http://mirror.jmu.edu/pub/mariadb/repo/5.5/ubuntu trusty main'
apt-get update
apt-get install mariadb-server
``` 

Next, create directory `dropwizard` and clone the repository:
```
cd /
mkdir dropwizard
cd dropwizard
git clone https://github.com/Wilmersdorf/DropwizardAuthJwtExample.git
cd DropwizardAuthJwtExample
```

Next, create database `daedb` and fill it with seed data:
```
mysql -u root -p
create database daedb;
exit;
cd etc/mariadb
mysql -u root -p daedb<mariadb_delete_init_add_admin.sql
```

Go back to the main folder of our project and change the database password in the dae.yml:
```
cd /dropwizard/DropwizardAuthJwtExample
vi dae.yml
```
For test purposes, do not change `jwtSignatureSecret` in `dae.yml`, because otherwise the seed admin user will not work.

Start MariaDb:
```
service mysql start
```

Build the project:
```
gradle clean shadow
```

Start the project:
```
java -Dfile.encoding=UTF-8 -jar build/libs/DropwizardAuthJwtExample-all.jar server dae.yml
```

Download the example android app from [here](https://github.com/Wilmersdorf/DropwizardAuthJwtExampleApp). Change the url in the login screen to your amazon `Public DNS`, it shoud look something like 
```
hhtp://ec2-xxx-xxx-xxx-xxx.xxx.compute.amazonaws.com
```
The admin user is `admin@test.io` and its pw is `adminpw`.

Note: The integration and unit tests can be run with
```
gradle test --rerun-tasks
```