

## 1.  Repository Configuration Differences:

The build failed due to unresolved dependencies and insecure/incorrect repository configurations. Key issues included:

* Servlet API 3.0.1: Unresolvable from deprecated HTTP repositories.

* Maven Warnings: Duplicate plugin declarations and missing versions.

* HTTP Repositories: Blocked by modern Maven due to security policies.
### Changes Implemented

* Change the POM file to more secure `https` repositories.

* The Maven build fails due to unresolved dependency `javax.servlet:servlet-api:3.0.1` from the Spring milestone repository (`HTTP 405 error`), after verify repository configurations, the  Servlet API has been update to `javax.servlet-api:4.0.1` in:          
 
```bash
<artifactId>servlet-api</artifactId>
```
to

```bash
<artifactId>javax.servlet-api</artifactId>
```
the version was change in:

```bash
<servlet-api.version>3.0.1</servlet-api.version>
```
to 

```bash
<servlet-api.version>4.0.1</servlet-api.version>

```

* Removed duplicate maven-war-plugin and add version.

```bash
<plugin>
  <artifactId>maven-war-plugin</artifactId>
</plugin>  
```
also after removed duplicated, add:

```bash
<plugin>
  <artifactId>maven-war-plugin</artifactId>
  <version>3.3.2</version> 
</plugin>  
```

* Change the facebook version in

```bash
<springframework.social.facebook.version>3.0.0.M3</springframework.social.facebook.version>

```
to

```bash
<springframework.social.facebook.version>2.0.3.RELEASE</springframework.social.facebook.version>

```
### Another warnings

* [WARNING] The artifact org.hibernate:hibernate-validator:jar:6.0.6.Final has been relocated to org.hibernate.validator:hibernate-validator:jar:6.0.6.Final  

*  Change the dependency block in:
```bash 
<groupId>org.hibernate</groupId>
            
```

to

```bash 
<groupId>org.hibernate.validator</groupId>
```

* Postgresql conector version

```bash
<postgresql.connector.version>42.1.4</postgresql.connector.version>

```
to 

```bash
<postgresql.connector.version>42.2.5</postgresql.connector.version>

```



 