There are two main ways to secure a service with Keycloak.  First, you can add the security constraints to a subsystem in the JBoss standalone.xml.  In this demo, we'll be using the other method, where we setup security in each war.  

Open JBoss developer studio.  Under Help, click Project Examples.  Choose to import the helloworld-rs project.  This is the simple JBoss example to create a simple rest service. We will add our configuration to this service so that only authenticated users can access the rest endpoints.  

###Add the Security Constraints to the web.xml
Open the example web.xml under src/webapp/WEB-INF.  In addition to the existing servlet mapping, we will add the following security constraints and roles.  Notice that these are the roles we added in our previous steps on the endpoints.

    <security-constraint>
        <web-resource-collection>
            <url-pattern>/rest/json</url-pattern>
        </web-resource-collection>
        <auth-constraint>
            <role-name>jsonuser</role-name>
        </auth-constraint>
    </security-constraint>
    
    <security-constraint>
        <web-resource-collection>
            <url-pattern>/rest/xml</url-pattern>
        </web-resource-collection>
        <auth-constraint>
            <role-name>xmluser</role-name>
        </auth-constraint>
    </security-constraint>
    
    <login-config>
        <auth-method>KEYCLOAK</auth-method>
        <realm-name>techtalk</realm-name>
    </login-config>

    <security-role>
        <role-name>jsonuser</role-name>
        <role-name>xmluser</role-name>
    </security-role>

###Copy the keycloak.json
Locate the keycloak.json file we downloaded earlier.  Place it in the WEB-INF folder for the project.  It should be similar to the following.  Notice that the resource specified is the specific client we setup.  This json file should not be shared with other clients unless they will share all roles and logins.  

    {
      "realm": "techtalk",
      "realm-public-key": "MIIBIj.....rRNJ4QIDAQAB",
      "auth-server-url": "http://localhost:8080/auth",
      "ssl-required": "external",
      "resource": "helloworld",
      "public-client": true,
      "use-resource-role-mappings": true
    }

###Build and Deploy
Build the project with the maven install directive either through eclipse or on the command line.  This will generate the jboss-helloworld-rs.war file.  Deploy this on your client JBoss server at $JBOSS_HOME2/standalone/deployments/

Next, visit  http://localhost:8181/jboss-helloworld-rs/.  You will see two options, JSON and XML.  Click on the JSON link and you will be taken to the login page for the helloworld client.  Login as json1.  You should see the Hello World JSON message.   Return to the base url and click on the XML link.  You will recieve a forbidden message since the user json1 only has user permissions for the jsonuser role.  Try to login to the xml1 user and verify that you can only access the xml endpoint.  (Note: since this is a simple example, we didn't implement a logout.  You can logout of a user by visiting the account page http://localhost:8080/auth/realms/techtalk/account)