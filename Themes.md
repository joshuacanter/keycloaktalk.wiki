Keycloak tries to provide as many useful modules as possible for out of the box use.  Some clients will wish to create their own modules from scratch, but Keycloak allows its modules to be easily customized to many purposes.  Using a combination of freemarker templates, stylesheets, scripts, and bundles, most pages can be customized to many customer needs

###Customizing the Login
The most used page in any SSO deployment will more than likely be the login page.  We can easily change the feel of the page with a few tweaks.

Enter the directory where you deployed Keycloak.  At the top level of $JBOSS_HOME, you will notice a themes directory.  In this directory, Keycloak provides the base and keycloak themes.  Create a new directory called richmond by copying the keycloak directory.

Enter your new richmond directory.  You will notice that many modules are represented here that can be customized including the user account module, emails(when keycloak sends out messages), and the login page.  For now, we're just going to customize the login.  In the login directory, you will notice the resources folder and a theme.properties file.  Open this file.

In the properties file, you will notice that we're using base as a parent.  This allows base to provide the freemarker template for our login module.  We also are importing common/keycloak for various tools that the keycloak developers built.  We can also supply our own freemarker templates or scripts if we so desire.  For now, just change the following field.

    kcLogoLink=http://jobs.redhat.com

Next, enter into the resources folder.  This is a typical resources folder containing subfolders for css and images.  Open the login.css file within the css folder.  

This is a typical css file with entries for each div.  Notice also towards the bottom of the file the media tags for different browser configurations.  We're going to make a couple tweaks to this file to change the look and feel.

First, find the .login-pf body element.  We're looking to change the logo to something more suited for our talk.  Find a suitable background or use the packaged Richmond.png in the theme solution provided and place it in the img folder. Since this is a body logo, it will cover the entire body section.  Otherwise you may just wish to experiment with background colors or other css fun.

    .login-pf body {
        background: #0f0f0f url("../img/Richmond.png") top left no-repeat;
        background-size: cover;
    }

Next, find the #kc-logo-wrapper.  We will do a similar thing for our logo.  

    #kc-logo-wrapper {
        background-image: url("../img/rvalogo.png");
        background-repeat: no-repeat;

        height: 42px;
        width: 125px;
    }

Lastly, find the #kc-container-wrapper for the min-width:768px.  This box contains the login details, so we would like to move it around and change its dimensions.  Feel free to experiment or use the following:
    #kc-container-wrapper {
        bottom: 13%;
        right: 10%;
        position: absolute;
        width: 50%;
	background-color: #333;
	opacity: .9;
    }

Now, we have a completed theme.  Return to the Keycloak administration console.  In our techtalk realm, go to the themes tab.  When you choose the dropdown for the Login Theme, you should see the new richmond theme.  Choose this and save.  

Visit the account page for your realm (http://localhost:8080/auth/realms/techtalk/account) to view the new creation.  This simple css change allowed a much different look, so with freemarker and further scripting, these pages can be modified to fit most use cases.  