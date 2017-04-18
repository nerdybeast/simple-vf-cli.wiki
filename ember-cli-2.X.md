# How to use with ember-cli

### Setup ember project

Follow the instructions at [ember.js](https://emberjs.com/) and [ember-cli](https://ember-cli.com/) to create a new ember project.

In the `config/environment.js` file, change this line:

```javascript
locationType: 'auto'
```

to 

```javascript
locationType: 'hash'
```

This is needed to ensure ember's routing works correctly on a Visualforce page.

**NOTE: If you have an existing ember cli project, you should be able to change this one line to get it working in a visualforce page as well.**

Now run `ember serve` to get this app up and running on ember's default port (which is most likely 4200):

![New visualforce page just created](https://raw.githubusercontent.com/nerdybeast/simple-vf-cli/master/images/welcome-page-local.PNG)

Now leave this terminal window running off to the side.

### Simple VF Setup

Ensure you have the simple-vf-cli installed:

```
npm install simple-vf-cli -g
```

Execute this command to ensure it has been installed correctly:

```
svf --version
```

Now run the `auth` command to get connected to a Salesforce org:

```
svf auth
```

This will walk you through the steps to authenticate to a given Salesforce org.

**NOTE: Your authentication credentials are stored securely on your machine and are never ever transferred across the wire.**

Next, execute the `new` command to create a new visualforce page.  

```
svf new
```

You should now see a new page created in your Salesforce org which looks very similar to this:

![New visualforce page just created](https://raw.githubusercontent.com/nerdybeast/simple-vf-cli/master/images/newpage.PNG)

Now that we have a shiny new visualforce page to work with, we need to expose our ember app to this visualforce page using the `serve` command:

```
svf serve
```

This will ensure your org has the needed custom settings (will create them on the fly if needed) and will start the ngrok tunnel needed for the visualforce page to see the ember app you have running locally.

### Visualforce page setup

First step is to copy over all the `<meta ... />` tags from the ember app's output html file. You can find this file at `dist/index.html` in the ember app directory. Here's what my sample app's `dist/index.html` looks like:

![dist/index.html](https://raw.githubusercontent.com/nerdybeast/simple-vf-cli/master/images/dist-index-html.PNG)

Take all those `<meta ... />` tags and copy them over to the new visualforce page (**NOTE: You will only have to do this one time**).  Your updated visualforce page should now look like this:

![meta tags added](https://raw.githubusercontent.com/nerdybeast/simple-vf-cli/master/images/updated-meta-tags.PNG)

Next we need to change the commented out script & style tags to match their corresponding names in the ember app.  As you can see from the ember output html file, it makes use of 4 resources:

```
<link rel="stylesheet" href="/assets/vendor.css">
<link rel="stylesheet" href="/assets/tickets.css">

<script src="/assets/vendor.js"></script>
<script src="/assets/tickets.js"></script>
```

**NOTE: My sample ember app is called `tickets` so everywhere you see this (such as `tickets.css`) you need to change to match the name of your ember app.**

We now need to update the script & style tags on the visualforce page to point to these same relative paths like so:

![updated resource tags](https://raw.githubusercontent.com/nerdybeast/simple-vf-cli/master/images/updated-resource-tags.PNG)

**NOTE: We have not yet updated the script & style tags that point to a static resource because we have not deployed this app yet so this static resource does not exist yet.**

### Viewing the app!

Now that you have:
* A terminal with the ember application running
* A terminal with the simple-vf tunnel running

You can navigate to the visualforce page you just created and you should see the ember app displayed!

**NOTE: Ignore the missing "Under construction" image, this is a problem with ember's welcome page only and won't effect your development of this app.**

![Your ember app running in Salesforce](https://raw.githubusercontent.com/nerdybeast/simple-vf-cli/master/images/welcome-page-remote.PNG)

### Deploying this app

In the terminal where the simple-vf tunnel is running, hit enter to stop the tunnel and disable development mode on that visualforce page.

**NOTE: You want to always be sure to stop the simple vf tunnel in this way, simply closing the terminal window will fail to turn off development mode for the visualforce page. You can fix this by either starting the tunnel again for the same page and then stopping it appropriately.**

Now execute the `deploy` command:

```
svf deploy
```

This will zip up the ember app and deploy it as a static resource to your Salesforce org.  Next we need to fix the other script & style tags on the visualforce page that point to this static resource.

Simply uncomment the commented-out tags and fix their path to match the ones we previously added, example:

```
Change this line:
<!--<link href="{!URLFOR($Resource.Tickets, '/path/to/your/static/resource/stylesheet.css')}"></link>-->

to:
<link href="{!URLFOR($Resource.Tickets, '/assets/vendor.css')}"></link>
<link href="{!URLFOR($Resource.Tickets, '/assets/tickets.css')}"></link>

and then change this line:
<!--<script src="{!URLFOR($Resource.Tickets, '/path/to/your/static/resource/script.js')}"></script>-->

to: 
<script src="{!URLFOR($Resource.Tickets, '/assets/vendor.js')}"></script>
<script src="{!URLFOR($Resource.Tickets, '/assets/tickets.js')}"></script>
```

**NOTE: Remember to change `tickets` to your app's name.**

Now your visualforce page should look like:

![All meta, script, & style tags updated](https://raw.githubusercontent.com/nerdybeast/simple-vf-cli/master/images/all-tags-updated.PNG)