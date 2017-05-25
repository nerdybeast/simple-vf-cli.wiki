# How to use simple-vf-cli with ember-cli

In this tutorial we will be creating a visualforce page using ember-cli

## What we will be building

Lets create a custom visualforce page called **Tickets** that will display a list of "tickets" for a given account.

## Setup ember project

Follow the instructions at [ember.js](https://emberjs.com/) and [ember-cli](https://ember-cli.com/) to create a new ember project and be sure call the app "tickets".

```bash
C:\projects\visualforce>
> ember new tickets
> cd ./tickets

C:\projects\visualforce\tickets>
> ember serve
```

![ember serve](https://raw.githubusercontent.com/nerdybeast/simple-vf-cli/master/images/ember-serve.png)

Now that you've run the `ember serve` command, you should see the app running on localhost at port 4200:

![New visualforce page just created](https://raw.githubusercontent.com/nerdybeast/simple-vf-cli/master/images/welcome-page-local.PNG)

There is only one change you need to make in order for this ember app to run correctly inside of a visualforce page. In the `config/environment.js` file, change this line:

```javascript
locationType: 'auto'
```

to 

```javascript
locationType: 'hash'
```

*This is needed to ensure ember's routing works correctly on a Visualforce page.*

**NOTE: If you have an existing ember cli project, you should be able to change this one line to get it working in a visualforce page as well.**

Now leave this terminal window up and running and push it off to the side.

## Simple VF Cli Setup

In a new terminal winodw, ensure you have the simple-vf-cli installed globally on your computer:

```bash
npm install simple-vf-cli -g
```

After the installation is complete, execute this command to ensure it has been installed correctly:

```bash
svf --version
```

Now run the `auth` command to get connected to a Salesforce org. This will walk you through the steps to authenticate to a given Salesforce org.

```bash
svf auth
```

**NOTE: Your authentication credentials are stored securely on your machine and are never ever transferred across the wire.**

Next, execute the `new` command to create a new visualforce page.  

```bash
svf new
```

You should now see a new page created in your Salesforce org which looks very similar to this:

```html
<apex:page controller="TicketsController" showHeader="false" standardStylesheets="false" sidebar="false" applyHtmlTag="false" applyBodyTag="false" docType="html-5.0">
  <html>
    <head>
      <title>Tickets</title>
      <meta name="viewport" content="width=device-width, initial-scale=1" />

      <!--UNCOMMENT THIS LINE AFTER UPDATING THE PATH TO YOUR STATIC RESOURCE STYLESHEET-->
      <!--<link href="{!URLFOR(IF(IsUnderDevelopment, SimpleVfPageConfig.TunnelUrl__c, $Resource.Tickets)) + '/path/to/your/stylesheet.css'}" rel="stylesheet" />-->

    </head>
    <body>

      <!--UNCOMMENT THIS LINE AFTER UPDATING THE PATH TO YOUR STATIC RESOURCE SCRIPT-->
      <!--<script src="{!URLFOR(IF(IsUnderDevelopment, SimpleVfPageConfig.TunnelUrl__c, $Resource.Tickets)) + '/path/to/your/script.js'}"></script>-->

    </body>
  </html>
</apex:page>
```

Now that we have a shiny new visualforce page to work with, we need to expose our ember app to this visualforce page using the `serve` command:

```
svf serve
```

This will ensure your org has the needed custom settings (will create them on the fly if needed) and will start the ngrok tunnel needed for the visualforce page to see the ember app you have running locally.

### Visualforce page setup

First step is to copy over all the `<meta ... />` tags from the ember app's output html file. You can find this file at `dist/index.html` in the ember app directory. Here's what my sample app's `dist/index.html` looks like:

![dist/index.html](https://raw.githubusercontent.com/nerdybeast/simple-vf-cli/master/images/tickets-dist-index-html.png)

Next we need to change the commented out script & style tags to match their corresponding names in the ember app.  As you can see from the ember output html file, it makes use of 4 resources:

```html
<link rel="stylesheet" href="/assets/vendor.css">
<link rel="stylesheet" href="/assets/tickets.css">

<script src="/assets/vendor.js"></script>
<script src="/assets/tickets.js"></script>
```

We now need to update all the **meta**, **script** & **style** tags on the visualforce page to point to these same relative paths like so:

```html
<apex:page controller="TicketsController" showHeader="false" standardStylesheets="false" sidebar="false" applyHtmlTag="false" applyBodyTag="false" docType="html-5.0">
  <html>
    <head>
      
      <title>Tickets</title>

      <meta charset="utf8" />
      <meta name="description" content="" />
      <meta http-equiv="X-UA-Compatible" content="IE=edge" />
      <meta name="viewport" content="width=device-width, initial-scale=1" />
      <meta name="Tickets/config/environment" content="%7B%22modulePrefix%22%3A%22Tickets%22..." />

      <link href="{!URLFOR(IF(IsUnderDevelopment, SimpleVfPageConfig.TunnelUrl__c, $Resource.Tickets)) + '/assets/vendor.css'}" rel="stylesheet" />
      <link href="{!URLFOR(IF(IsUnderDevelopment, SimpleVfPageConfig.TunnelUrl__c, $Resource.Tickets)) + '/assets/tickets.css'}" rel="stylesheet" />

    </head>
    <body>

      <script src="{!URLFOR(IF(IsUnderDevelopment, SimpleVfPageConfig.TunnelUrl__c, $Resource.Tickets)) + '/assets/vendor.js'}"></script>
      <script src="{!URLFOR(IF(IsUnderDevelopment, SimpleVfPageConfig.TunnelUrl__c, $Resource.Tickets)) + '/assets/tickets.js'}"></script>

    </body>
  </html>
</apex:page>
```

### Viewing the app!

Now that you have:
* A terminal with the ember application running
* A terminal with the simple-vf tunnel running

You can navigate to the visualforce page you created and you should see the ember app displayed!

**NOTE: Ignore the missing "Under construction" image, this is a problem with ember's welcome page only and won't effect your development of this app.**

![Your ember app running in Salesforce](https://raw.githubusercontent.com/nerdybeast/simple-vf-cli/master/images/welcome-page-remote.PNG)

## Deploying this app

In the terminal where the simple-vf tunnel is running, hit enter to stop the tunnel and disable development mode on that visualforce page.

**NOTE: You want to always be sure to stop the simple vf tunnel in this way, simply closing the terminal window will fail to turn off development mode for the visualforce page. You can fix this by either starting the tunnel again for the same page and then stopping it appropriately.**

Now execute the `deploy` command:

```
svf deploy
```

This will zip up the ember app and deploy it as a static resource to your Salesforce org.

Now when you navigate to this visualforce page, the ember app will be served from a Salesforce static resource instead of from your computer.