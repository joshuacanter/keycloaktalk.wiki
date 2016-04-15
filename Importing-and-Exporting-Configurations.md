Keycloak allows for easy imports and exports of configurations.  By exporting configurations, you can easily setup multiple servers the same way.  This is useful for checking in configurations into source control or for fast testing environment setup.  

###Exporting a configuration to a single file
Keycloak only takes a single action to export the configuration.  Shutdown you server if it is currently running and restart it with the following arguments.  

    ./standalone.sh -Dkeycloak.migration.action=export -Dkeycloak.migration.provider=singleFile -Dkeycloak.migration.file=keycloak-server.json

You will notice after Keycloak has fully booted that a new file "keycloak-server.json" has been created.  If you view the file, you can see that the configurations we have made are all present in the json file.  This file can be uploaded and used to restore a configuration.  

###Importing a configuration
Shutdown your existing Keycloak server.  Extract the Keycloak standalone installation in another directory.  We will now import our backup file. Run the following command to import a file while starting up your new Keycloak server. 

    ./standalone.sh -Dkeycloak.migration.action=import -Dkeycloak.migration.provider=singleFile -Dkeycloak.migration.file=/path/to/keycloak-server.json -Dkeycloak.migration.strategy=OVERWRITE_EXISTING

Visit the Keycloak console at http://localhost:8080/auth and login.  You will see that your configuration has been added to the new Keycloak instance, even down to the user permissions previously set.  