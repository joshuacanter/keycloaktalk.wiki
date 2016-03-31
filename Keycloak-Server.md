###Setup Keycloak Server
Keycloak has been created to be as easy as possible to setup.  It comes in two main varieties, the standalone server or the overlay.  This lab will go through the steps to setup the Keycloak sever on an existing JBoss EAP server.  

Extract JBoss to your desired location.  

Extract the Keycloak overlay.  The file structure is the same as the JBoss server.  As such, you can copy the contents of the extracted overlay folder into $JBOSS_HOME.  

Startup the server by running the standard standalone profile.

    cd $JBOSS_HOME/bin
    ./standalone.sh

In another terminal, we will run the keycloak install scripts.

    cd $JBOSS_HOME/bin
    ./jboss-cli --file=keycloak-install.cli

Restart the JBoss server.  After restart, visit http://localhost:8080/auth to ensure that Keycloak is now running.  The server will ask you to create the initial admin user.   Alternatively, you can use the add-keycloak-user.sh script in $JBOSS_HOME/bin to add the user.

###Realm setup
Login to the keycloak administration console with your newly created credentials.  Generally, we don't want to use the Master realm.  That should only be used for administrative purposes and access should be highly restricted.

To create a new realm, mouse over the current realm name (Master) to reveal the realm list.  Click Add Realm.  

If an existing configuration for your realm exists, you can import the configuration here.  Otherwise, default settings will be used.  For this demo, name your realm techtalk.   
