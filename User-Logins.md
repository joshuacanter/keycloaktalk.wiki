###User Federation
Login to the Keycloak console and choose the techtalk realm.  Under the Configure subheading, choose User Federation.

Here, we can setup Keycloak to talk to our User Stores.  It is important to note that Keycloak simply replicates the data in the User store servers, which it will sync periodically, and does not access it realtime.  Keycloak will have access to any of the fields from these servers and has full mapping capabilities.  Keycloak supports LDAP(and Active Directory through LDAP) and Kerberos.  You may also create your own Service Provider Interface if you so desire.  For more information, visit the [Keycloak wiki](https://keycloak.github.io/docs/userguide/keycloak-server/html/user_federation.html).  

###Social Logins
We can also choose to allow another service to do our authentication.  For this, we will use the Social Login capability that keycloak has.  This will connect to an OAuth server and allow our users to login with a third party password.  This demonstration will use GitHub as an example.  

At the Keycloak administration console, choose the Identity Providers option.  At the Add Provider dropdown, can see that we can provide a SAML, OpenId Connect, or Keycloak provider as well as many preset social providers.   Choose the GitHub provider.  


At the registration page, we can see that we need some client info.  Open a new browser tab and go to https://github.com/settings/applications.  Here, we 