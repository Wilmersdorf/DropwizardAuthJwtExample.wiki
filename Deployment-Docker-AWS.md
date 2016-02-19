This wiki page explains how to deploy to AWS with docker.

First, download and install the [Docker Toolbox](https://www.docker.com/products/docker-toolbox).

Then, create a public repository username/dropwizard-auth-jwt-example on [Docker Hub](https://hub.docker.com/).

Clone [this](https://github.com/Wilmersdorf/DropwizardAuthJwtExample.git) repository with git on your local machine.

Open the windows command line, navigate to the main folder DropwizardAuthJwtExample, and build the fat jar with [gradle](gradle.org).
```
gradle clean shadowJar
```

