This project uses
- [dropwizard](http://www.dropwizard.io/) as the java framework
- [gradle](https://gradle.org/) for dependency management
- [google guice](https://github.com/google/guice) for dependency injection
- [jdbi](http://jdbi.org/) for database connection
- [MariaDB](https://mariadb.org/) as our preferred SQL database
- [H2](http://www.h2database.com) in-memory database for testing
- [jose.4.j](https://bitbucket.org/b_c/jose4j/wiki/Home) to generate and read json web tokens

The main class, which also does the dependency injection, is [DaeApplication] (https://github.com/Wilmersdorf/DropwizardAuthJwtExample/blob/master/src/main/java/brach/stefan/dae/DaeApplication.java).  

The new authorization and authentication mechanism of [dropwizard 0.9](https://github.com/dropwizard/dropwizard/wiki/Upgrade-guide-0.8.x-to-0.9.x) is implemented in the classes
- [TokenAuthFilter](https://github.com/Wilmersdorf/DropwizardAuthJwtExample/blob/master/src/main/java/brach/stefan/dae/auth/TokenAuthFilter.java)
- [UserRoleAuthorizer](https://github.com/Wilmersdorf/DropwizardAuthJwtExample/blob/master/src/main/java/brach/stefan/dae/auth/UserRoleAuthorizer.java)
- [AuthTokenAuthenticator](https://github.com/Wilmersdorf/DropwizardAuthJwtExample/blob/master/src/main/java/brach/stefan/dae/auth/AuthTokenAuthenticator.java)

This mechanism allows to add role-based authorization by adding `@RolesAllowed("NORMAL")` or `@RolesAllowed("ADMIN")` to resource files (see [UserResource](https://github.com/Wilmersdorf/DropwizardAuthJwtExample/blob/master/src/main/java/brach/stefan/dae/rest/resource/UserResource.java) and [AdminResource](https://github.com/Wilmersdorf/DropwizardAuthJwtExample/blob/master/src/main/java/brach/stefan/dae/rest/resource/AdminUserResource.java)).

Passwords are seeded and hashed via [PasswordHash](https://github.com/Wilmersdorf/DropwizardAuthJwtExample/blob/master/src/main/java/brach/stefan/dae/auth/PasswordHash.java). The Json Web Tokens are created by [JwtBuilderServiceImpl](https://github.com/Wilmersdorf/DropwizardAuthJwtExample/blob/master/src/main/java/brach/stefan/dae/service/auth/impl/JwtBuilderServiceImpl.java) and read via [JwtReaderServiceImpl](https://github.com/Wilmersdorf/DropwizardAuthJwtExample/blob/master/src/main/java/brach/stefan/dae/service/auth/impl/JwtReaderServiceImpl.java).

Signup, Login, User and Admin service implementations are located under [src/main/java/brach/stefan/dae/service/impl](https://github.com/Wilmersdorf/DropwizardAuthJwtExample/tree/master/src/main/java/brach/stefan/dae/service/impl).

The integration tests can be found under [src/test/java/brach/stefan/dae/rest/resource](https://github.com/Wilmersdorf/DropwizardAuthJwtExample/tree/master/src/test/java/brach/stefan/dae/rest/resource).