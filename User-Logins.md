###User Federation
Login to the Keycloak console and choose the techtalk realm.  Under the Configure subheading, choose User Federation.

Here, we can setup Keycloak to talk to our User Stores.  It is important to note that Keycloak simply replicates the data in the User store servers, which it will sync periodically, and does not access it realtime.  Keycloak will have access to any of the fields from these servers and has full mapping capabilities.  Keycloak supports LDAP(and Active Directory through LDAP) and Kerberos.  You may also create your own Service Provider Interface if you so desire.  For more information, visit the [Keycloak wiki](https://keycloak.github.io/docs/userguide/keycloak-server/html/user_federation.html).  

###Social Logins
We can also choose to allow another service to do our authentication.  For this, we will use the Social Login capability that keycloak has.  This will connect to an OAuth server and allow our users to login with a third party password.  This demonstration will use GitHub as an example.  

At the Keycloak administration console, choose the Identity Providers option.  At the Add Provider dropdown, can see that we can provide a SAML, OpenId Connect, or Keycloak provider as well as many preset social providers.   Choose the GitHub provider.  

At the registration page, we can see that we need some client info.  First, copy the Redirect URI, as we need it to register our app.  

Open a new browser tab and go to https://github.com/settings/applications.  Here, we need to create a new application so that Keycloak will talk with GitHub.  Click on Developer Applications and then Register New Application.  

Enter the following for the new app:

    Application Name: techtalk
    Homepage URL:     http://localhost:8080/
    Authorization callback URL: copied value

Click Create Application.  This will generate a Client ID and Client Secret.  Now, go back to Keycloak and enter these values in the required fields.  Click Save to create your provider.  

Now, when you visit the Login page for the application, you will see an additional link to allow GitHub logins. Click on this link.  If you are logged in, you will see that techtalk has requested access to your GitHub account.  After you authorize, Keycloak will ask you for additional information for the account, then will allow access to the account page.

