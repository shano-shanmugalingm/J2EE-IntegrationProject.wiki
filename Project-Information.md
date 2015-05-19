# J2EE-Integration Project Exercise

**Pre-requisites**

1.  Application was deployed and tested in JBoss 7.0 Runtime Environment.

2.  In order for this application to work the following should be set

    * The Data Source
       * It uses **MYSQL** as the under lying data source.  This could be changed in :
                    `src/main/resources/META-INF/persistence.xml`

       * If we are going to use the default data source then we need to have the data source configured in the Application Server.  The name of the Data Source should be **UnicoDS**.  The JNDI name of the Data Source should be `java:jboss/datasources/UnicoDS`

  * The JMS Queue

    A queue named **UnicoQueue** should be created.  This will `java:jboss/queues/UnicoQueue` as it's JNDI Name

3.  The application (Source Code) uses Maven as it's build tool.  The Build is based on a Profile, which includes Integration Test, that tests the full life cycle of the System.  The following should be performed to build the System.

    * `mvn clean package -P arquillian-jbossas-remote-7`
       This will perform a clean build and create the WAR file.

    *  If the Application Server is up and running the integration-test goal could be executed.  The goal for the integration goal is `mvn integration-test -P arquillian-jbossas-remote-7`

**Exposed Service Method**

1.  The REST Service API
    
    * `public String push(int i1, int i2)` is exposed as a POST request.  The following is the POST URL :
       `http://<hosted URL>/unico-calculator/rest/service/addNumbers`

       * Expected Media Type is - application/x-www-form-urlencoded
       * Parameters Example : ?param1=5500&param2=3000
       * Style : QUERY and LEVEL : RESOURCE

       Returns true if the sequences was successfully added to the underlying JMS Queue.  False, in the event of any exceptions.

    * public List<Integer> list() is exposed as a GET service.  The following is the URL :
      <br>`http://<hosted URL>/unico-calculator/rest/service/list`.
      This service will return a JSON Object.

2. The SOAP Service API
  
   * The WSDL could be obtained by executing `http://<hosted URL>/unico-calculator/GCDService?wsdl`
   * The following are the exposed Service methods
     * `public int gcd()` is exposed as `getGCD`

        At the time of execution if the Queue does not contain enough information to process the GCD then 0 will be returned.  If any exceptions occur -1 will be returned.  if succeeds then a positive integer will be returned.

     * `public List<Integer> gcdList()` is exposed as `getAllGCD`
     * `public int gcdSum()` is exposed as `getSumOfAllGCD`

**Technology Stack**

   * JBoss Enterprise Application Server 7
   * Java 8
   * Java EE 6
   * Junit 4.12 / Arquillian 1.1.8 Final
   * Maven
   * Eclipse IDE for development

**Others**

Logging is not incorporated.
Exceptions are handled.  However, they are not bubbled up and displayed to the user.