

## Repository Configuration Issues:

The build failed due to unresolved dependencies and insecure/incorrect repository configurations. Key issues included:

* Servlet API 3.0.1: Unresolvable from deprecated HTTP repositories.

* Maven Warnings: Duplicate plugin declarations and missing versions.

* HTTP Repositories: Blocked by modern Maven due to security policies.

### Changes Implemented

**1. Updated Repository URLs**

* Changed deprecated `http` reposittory URLs to more secure `https` in the `pom.xlm` file.

**2. Servlet API Dependency Fix**

 * The build failed due to an unresolved dependency:

```bash
<artifactId>servlet-api</artifactId>
```
* Issue: `javax.servlet:servlet-api:3.0.1` was no longer resolvable from the Spring milestone repository (`HTTP 405 error`).
* Fix: Upgraded to `javax.servlet-api:4.0.1`:

```bash
<artifactId>javax.servlet-api</artifactId>
```
* Also the version reference was update in:

```bash
<servlet-api.version>3.0.1</servlet-api.version>
```
to 

```bash
<servlet-api.version>4.0.1</servlet-api.version>

```
**3. Maven Pluguin Cleanup**
* Removed duplicate `maven-war-plugin` and add version.

Before:
```bash
<plugin>
  <artifactId>maven-war-plugin</artifactId>
</plugin>  
```
After:

```bash
<plugin>
  <artifactId>maven-war-plugin</artifactId>
  <version>3.3.2</version> 
</plugin>  
```

**4. Downgraded Facebook API Dependency**
* Updated Spring Social Facebook version from an unstable milestone release to a stable version:

```bash
<springframework.social.facebook.version>3.0.0.M3</springframework.social.facebook.version>
```
to

```bash
<springframework.social.facebook.version>2.0.3.RELEASE</springframework.social.facebook.version>
```

**5. Hibernate Validator Relocation Fix**
* Resolved Maven warning:
             [WARNING] The artifact `org.hibernate:hibernate-validator:jar:6.0.6.Final` has been relocated

*  Changed:

```bash 
<groupId>org.hibernate</groupId>
            
```

to

```bash 
<groupId>org.hibernate.validator</groupId>
```

**6. PostgreSql Conector Update**
* Upgraded PostgreSQL JDBC driver for better compatibility and security:


```bash
<postgresql.connector.version>42.1.4</postgresql.connector.version>

```
to 

```bash
<postgresql.connector.version>42.2.5</postgresql.connector.version>

```



 