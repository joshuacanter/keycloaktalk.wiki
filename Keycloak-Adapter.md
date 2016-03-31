###JBoss Setup
Create a new instance of your JBoss Server separately from your Keycloak server.  This server will be where we deploy our client applications.  Since we're running two instances of JBoss on the same box, ensure that the port offset option is used.

Once the boss server is setup, extract the contents of the keycloak wildfly adapter into your $JBOSS_HOME2.  Similarly to the overlay, this provides a cli script to create the necessary subsystems.  In one terminal, start JBoss with a port offset.

    cd $JBOSS_HOME2/bin
    ./standalone.sh -Djboss.socket.binding.port-offset=101

In another terminal, again go to the bin directory and run the adapter install script.

    cd $JBOSS_HOME2/bin
    ./jboss-cli.sh  --connect --controller=localhost:10091 --file=adapter-install.cli

Restart this JBoss server for the changes to the subsystems to take effect.  