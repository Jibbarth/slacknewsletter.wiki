To avoid generating an [old legacy token](https://api.slack.com/custom-integrations/legacy-tokens), which is not recommended, we can create an Application and use it's token.


## Step 1: Create your app
Got to https://api.slack.com/apps and click on **Create New App**

![Create App](https://user-images.githubusercontent.com/3168281/48911626-83854880-ee73-11e8-830a-69f89c87de96.png)

## Step 2: Add Permissions
To be able to browse the slack History, you need to set some permissions 

![Add Permissions](https://user-images.githubusercontent.com/3168281/48911624-83854880-ee73-11e8-868b-46676ccb67c0.png)

And select theses scopes permissions 
* channels:history - Main permission to browse publics channels
* groups:history - To browse private channels *- optionnal*
* users:read - To get users informations (for gamification and top contributors in generated NewsLetter) *- optionnal*

![Scopes permissions](https://user-images.githubusercontent.com/3168281/48911623-83854880-ee73-11e8-971b-c8e3bf82abef.png)

## Step 3: Install the app in your workspace
To generate the token, install the app for your workspace.

![Install App in your workspace](https://user-images.githubusercontent.com/3168281/48911622-83854880-ee73-11e8-9bd1-944cb187a293.png)

Get the token generated, and put it in your .env file

![get token](https://user-images.githubusercontent.com/3168281/48912008-c398fb00-ee74-11e8-8939-2137d9f656ce.png)
