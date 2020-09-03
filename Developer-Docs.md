# Project status as per v1.3.0

Currently supported features / packages:

- services: automatic registration of AbstractServices
- accessors: automatic instantiation and context registration (key = entity type)
- security: login, authC/authZ filter, LDAP auth packages, mongodb auth, user & role management (only default implementations)
- persistence: mongodb-backed accessors
- server/container: comprehensive server design & management model (see diagram in docs part below), out-of-the-box support for mongodb persistence, security packages, web services & webapp deployments
- through viz: visualization & charting packages for angularjs & visualization session persistence for jetty (not integrated out-of-the-box in framework yet though) → repo “exense-visualization”
- testing: a turn-key embedded mongo test bench for JUnit compatible E2E Mongo-based tests

Upcoming features by priority:

- generic role management model & ldap-backed implementation
- plugin model & implementation for jetty
- client/server datatable packages
- generic JSON object storage (for instance: OOTB viz support)

# Exense Server model

![Exense server model](https://github.com/exense/exense-commons/blob/master/docs/images/server-model.png)

# AbstractStandardServer usage & features

## Starting the server

A single main class for all server implementations (allowing for the same “standard” runconf in every project), only the classpath changes (and the config file if necessary)

![Exense server model](https://github.com/exense/exense-commons/blob/master/docs/images/run-conf.png)

## Authentication

- You can switch between on/off as well as between accessor-based (password stored in the User entity in mongodb) and ldap:

```
authentication=true
ui.authenticator.type=ldap
```

- Here are the required settings for LDAP:

```
# ldaps means SSL
ui.authenticator.ldap.url=ldap://ldap.exense.ch:389
ui.authenticator.ldap.base=dc=exense,dc=ch
ui.authenticator.ldap.techuser=cn=admin,dc=exense,dc=ch
ui.authenticator.ldap.techpwd=<tech pwd>

#leave jks properties empty to use default truststore
ui.authenticator.ldap.ssl.pathToJks=src/test/resources/ldap.jks
ui.authenticator.ldap.ssl.jksPassword=my_jks_pwd
```

## Database

- MongoDB config:
```
db.host=localhost
db.port=27017
db.database=myexense
```

## Services

Automatic class registration is done against Jetty for classes implementing the Registrable interface. An even more implicit alternative could be to automatically lookup @Singleton’s and register these in the future.

```java
@Singleton
@Path("/myservice")
public class MyService implements Registrable{
...
}
```

## Accessors

- All CRUD accessors are currently instantiatied automatically and set into ServerContext with the corresponding AbstractOrganizable entity as a key, and the ServerContext is automatically bound:

```java
(ProductAccessor)context.get(Product.class.getName())
```

- Injecting accessors into service (option 1)

**MyServer.class**

```java
// nothing to do
```

**MyService.class**

```java
@Singleton
@Path("/myservice")
public class MyService implements Registrable{

	@Inject
	ServerContext context;
	
	private MyAccessor myAccessor;
	
	@PostConstruct
	public void init() {
		myAccessor= (MyAccessor )context.get(MyEntity.class.getName());
	}
```

- Injecting accessors into service (option 2)

**MyServer.class**

```java
@Override
protected void registerExplicitly_(ResourceConfig resourceConfig) {
resourceConfig.register(new AbstractBinder() {
  @Override
  protected void configure() {
  bind((MyAccessor)context.get(MyEntity.class.getName())).to(MyAccessor.class);
[…]
```

**MyService.class**

```java
@Singleton
@Path("/myservice")
public class MyService implements Registrable{

@Inject
MyAccessor MytAccessor;
```

## Testing

### EmbeddedMongoTestBench

- Why?

Because Mocks are useful for designing tests at the module level but by definition they are “dumb”. It’s still nice to run complex queries against the actual engine of MongoDB in order to build tests for accessor implementations or classes interacting directly with the accessor

- How?

Using flapdoodle’s embeded mongo allows the automatic download, start & stop of mongodb as a managed process, making it super easy to run JUnit based tests transparently both locally and on the build server. The proper version of MongoDB will automatically be downloaded (many operating systems are supported). The management of the embedded instance is provided by the abstract class “EmbeddedMongoTestbench” (from project exense-core-testing) which can be extended for concrete tests. 

- Example


```java
public class BasicHostAccessorTest extends EmbeddedMongoTestbench{

@Test
public void isCalled() {
	HostAccessorImpl hosts = new HostAccessorImpl(session);
	Assert.assertEquals(0, hosts.countAllUsers());
	Host host = new Host();
	host.setOwner("exense");
	host.setNetwork("stepcloud.fr");
	host.setUserCount(3);
	hosts.save(host);
	hosts.printAll();
	Assert.assertEquals(3, hosts.countAllUsers());
  }
}
```