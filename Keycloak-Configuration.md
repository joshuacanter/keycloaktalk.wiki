Login to the keycloak administration console with your newly created credentials.  Generally, we don't want to use the Master realm.  That should only be used for administrative purposes and access should be highly restricted.

####Create the realm
To create a new realm, mouse over the current realm name (Master) to reveal the realm list.  Click Add Realm.  

If an existing configuration for your realm exists, you can import the configuration here.  Otherwise, default settings will be used.  For this demo, name your realm techtalk.   

####Realm Options
Keycloak offers many customization options by default.  On the Realm Settings tab, go to the General tab.  Options for setting a display name and HTML Title are offered for even the default login module. Add an alias name to Display Name and a short message HTML Display name. 

Access the Login Tab.  Here you can enable and disable many options for your users.  Keycloak has the built in capabilities on the login page for user registration, password resets, and remember me functionality.  You can also allow or disallow users changing their own usernames, turn on email verification for users, or specify SSL requirements.  

Access the Theme tab.  Here, themes for the various default Keycloak pages.  By default, only base and Keycloak exist, but it's easy to create your own theme.  We will explore this option later in the lab.

Access the Tokens tab.  Here, options for various timings for tokens are available in one convenient place. 

####Clients
Click on the Clients main tab.  Here, we can see all of the registered clients for the realm and their base URLs.  Click on the base URL for the account client.  This takes you to a prebuilt account landing page for your users after they login.  As can be seen on the login page, your additions to the Realm display name appears as the message above the login box.  Go back to the Realm Settings tab and Login subtab.  Enable user registration, password reset, and remember me now.  Return to the account login page and refresh.  You will notice that new options were enabled simply by using the checkboxes in the realm settings.  

Return the to Clients tab.  Click Create in the upper right corner.  

For now, simply fill in Client ID.  We will be naming this client helloworld.  Press save. 

We now see the settings page for our helloworld client.  We are creating this client to protect a rest endpoint we will create.  Add the Valid Redirect URI as http://localhost:8181/jboss-helloworld-rs/*.  

Click on the Roles tab.  By default, the realm will use the roles from the master realm as well as any custom defined realms.  Create roles with the names xmluser and jsonuser.  

Click on the Installation tab.  Here, Keycloak will generate the needed configuration to register a client.  Keycloak will create the registration code necessary for adding a subsystem to a JBoss standalone.xml or a keycloak.json file to be placed in a protected war.  We will be using the specific war protection, so choose the Keycloak OICD JSON option and press download.  

####User Self Register
Open your your browser to http://localhost:8080/auth/realms/techtalk/account.  Click to Register a new user.  Register the user xml1.  This will take you straight to the account page.  Here, the user can do operations such as change their name, change their username if enabled, change passwords, or setup two factor authentication through an OTP Authenticator.

Click on Sessions.  Here, the user can see all everywhere they are logged in, including any tokens allowed for mobile platforms.  They can even choose to logout all current sessions.

Click on Applications.  Here, the user can see all clients for which they have access.  This user was given access to the Account and helloworld clients by default.  

####Editing Users
Return to the admin console.  In the main menu, under the manage group click on Users.  Click View All Users.  We can now see our new xml1 user.  Click on the username to view the user information.  Click on the Role Mappings tab for the xml1 user.  We can see a Client Roles dropdown with all of the clients for the Realm.  Choose the helloworld client.  We can see that the available roles are xmluser and jsonuser.   Add the xmluser role for our xml1 user.

####Registering Users
Under the Mange section, click on the Users option again.  This time, click the Add User button.  Create a json1 user.  As with the xml1 user, add a Role Mapping for jsonuser to the json1 user.  


Next, we will create and secure our application.