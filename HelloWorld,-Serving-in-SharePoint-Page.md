>This content is **Microsoft confidential** and should not be shared with anyone outside the organization that has the NDA in place with Microsoft.

<!-- TOC depthFrom:1 depthTo:6 insertAnchor:true orderedList:false updateOnSave:false withLinks:true -->

* [Overview](#overview)
* [Tutorial Pre-requisites](#tutorial-pre-requisites)
* [Step 1: Project Directory](#step-1-project-directory)
* [Step 2: Package the HelloWorld Web Part](#step-2-package-the-helloworld-web-part)
   * [Package Contents](#package-contents)
* [Step 3: Deploy HelloWorld Package to App Catalog](#step-3-deploy-helloworld-package-to-app-catalog)
* [Step 4: Install the App in Your Site](#step-4-install-the-app-in-your-site)
* [Step 5: Preview Web Part in a Classic SharePoint Page](#step-5-preview-web-part-in-a-classic-sharepoint-page)
   * [HostType.ClassicPage](#hosttypeclassicpage)
   * [Gulp Serve](#gulp-serve)
   * [Add HelloWorld web part to classic page](#add-helloworld-web-part-to-classic-page)
   * [Edit Web Part Properties](#edit-web-part-properties)
* [Step 6: Preview web part in a modern SharePoint page](#step-6-preview-web-part-in-a-modern-sharepoint-page)
* [Next Steps](#next-steps)

<!-- /TOC -->

<a id="markdown-overview" name="overview"></a>
## Overview
In this tutorial, we will deploy the client-side web part to SharePoint and see it working on a classic SharePoint server-side page and a modern client-side SharePoint page.

<a id="markdown-tutorial-pre-requisites" name="tutorial-pre-requisites"></a>
## Tutorial Pre-requisites
As a pre-requisite, you should have completed the following tutorials before you start this tutorial:
* [Tutorial 1 - HelloWorld Web Part](https://github.com/OfficeDev/SharePointUXFramework/wiki/HelloWorld-WebPart)
* [Tutorial 2 - HelloWorld, Talking to SharePoint](https://github.com/OfficeDev/SharePointUXFramework/wiki/HelloWorld,-Talking-to-SharePoint) 

Each step below will build on the previous so you will need to go through each step one by one to successfully complete this lab.

<a id="markdown-step-1-project-directory" name="step-1-project-directory"></a>
## Step 1: Project Directory
Switch to console and make sure you are still in the project directory used in Tutorial 1 and 2. 

Else, navigate to your project directory:

```
cd helloworld-webpart
```

If you still have `gulp serve` running, terminate the ask by pressing `Ctrl+C`

<a id="markdown-step-2-package-the-helloworld-web-part" name="step-2-package-the-helloworld-web-part"></a>
## Step 2: Package the HelloWorld Web Part
Unlike in the workbench and the new client-side pages, in order to support client-side web parts in classic SharePoint server-side pages, we will need to deploy and register the web part with SharePoint.

To do so, we will first need to package the HelloWorld web part.

Switch to Visual Studio Code. Make sure you have the `HelloWorld` web part project open. If not, open the project.

Open `package-solution.json` from `config` folder.

The `package-solution.json` defines the package metadata:

```javascript
{
  "solution": {
    "name": "chaksc-helloworld-webpart-client-side-solution",
    "id": "0afc2b87-a40f-4aec-8700-4dfb6ab9c884",
    "version": "1.0.0.0"
  },
  "paths": {
    "manifestsMatch": "dist/**/*.manifest.json",
    "zippedPackage": "chaksc-helloworld-webpart.spapp"
  }
}
```

By default:
* The manifest in the `dist` folder will be picked up to get your web part manifest and other assets
* The solution name and the zipped package will be prefixed with your Dev Kitchen alias which is represented as `youralias` in the config blog above.

> Read this wiki page - [Notes on Solution Packaging](https://github.com/OfficeDev/SharePointUXFramework/wiki/Notes-on-Solution-Packaging) - if you want to get familiar with packaging client-side solutions.

Switch to the console window, and type the following to package your client-side solution that contains the `HelloWorld` web part:

```
gulp package-solution
```

This will create the package in the `sharepoint\solution` folder:

```
youralias-helloworld-webpart.spapp
```

<a id="markdown-package-contents" name="package-contents"></a>
### Package Contents
The package uses SharePoint Features to package your web part. By default, the gulp task creates a:
* Feature for your web part
* .webpart file for your web part, which is an XML file that describes the Web Part

You can view the raw package contents in the `sharepoint` folder. 

<a id="markdown-step-3-deploy-helloworld-package-to-app-catalog" name="step-3-deploy-helloworld-package-to-app-catalog"></a>
## Step 3: Deploy HelloWorld Package to App Catalog
We now need to deploy the package we generated in the previous step to the App Catalog.

Navigate to your site's App Catalog:

```
http://yourtenantprefix.sharepoint.com/sites/apps
```

Upload or drag & drop the `youralias-helloworld-webpart.spapp` to the App Catalog.

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/upload-solution-app-catalog.png" alt="upload solution to app catalog" />

This will deploy the client-side solution package. 

Since this is a full trust client-side solution, SharePoint will display a message and ask you to trust the client-side solition to deploy.

![Trust client-side solution deployment](./images/sp-app-deploy-trust.png) 

Click `Deploy`

<a id="markdown-step-4-install-the-app-in-your-site" name="step-4-install-the-app-in-your-site"></a>
## Step 4: Install the App in Your Site
Navigate to the site collection you created for the tutorials:

```
http://yourtenantprefix.sharepoint.com/sites/devkitchen
```

Click on the `gears` icon on the top bar on the right and click `Add an app` to navigate to your Your Apps page.

In the Search box, type your Dev Kitchen alias and press `Enter` to filter your apps.

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/install-app-your-site.png" alt="add app to site" />

Click on the `youralias-hello-world-webpart-client-side-solution` app to install the app in the site.

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/app-installed-your-site.png" alt="trust app" />

<a id="markdown-step-5-preview-web-part-in-a-classic-sharepoint-page" name="step-5-preview-web-part-in-a-classic-sharepoint-page"></a>
## Step 5: Preview Web Part in a Classic SharePoint Page
Now that we have deployed and installed the client-side solution, lets add the web part to a classic SharePoint page.

<a id="markdown-hosttypeclassicpage" name="hosttypeclassicpage"></a>
### HostType.ClassicPage
Switch to Visual Studio Code and open `HelloWorldWebPart.ts` in `src\webparts\helloWorld` folder.

Replace `_renderListAsync()` method with the code below:

```ts
private _renderListAsync(): void {
    
    // Test environment
    if (this.host.hostType === HostType.TestPage) {
        this._getMockListData().then((response) => {
            this._renderList(response.value);
        });

        // SharePoint environment
    } else if (this.host.hostType === HostType.ModernPage) {
        this._getListData()
            .then((response) => {
                this._renderList(response.value);
            });
        // Classic SharePoint environment      
    } else if (this.host.hostType == HostType.ClassicPage) {
        this._getListData()
            .then((response) => {
                this._renderList(response.value);
            });
    }
}
```

As you can see, we now have added the code block to handle classic SharePoint Page where we check the `HostType` for classic page:

```
HostType.ClassicPage
```

Save the file.

<a id="markdown-gulp-serve" name="gulp-serve"></a>
### Gulp Serve
Remember that our resources such as .js, .css etc., are still available locally. 

Switch to Visual Studio Code and open `<your-webpart-guid>.manifest.json` in `src\webparts\helloWorld\dist` folder.

Notice the `internalModuleBaseUrls` property in the `loaderConfig` entry:

```json
"internalModuleBaseUrls": [
  "http://`your-local-machine-name`:4321/"
]
```

It still refers to your local machine.

So, before we add the web part to a SharePoint page, lets run the local server.

Switch to the console window that has the `helloworld-webparts` project directory.

Execute the gulp task to start serving from localhost:

```
gulp serve --nobrowser
```

> `--nobrowser` will not automatically launch the Web Part Workbench.

<a id="markdown-add-helloworld-web-part-to-classic-page" name="add-helloworld-web-part-to-classic-page"></a>
### Add HelloWorld web part to classic page
Switch to your browser and navigate to your site collection.

To create a classic page, navigate to `SitePages` library in your site.
* Click on the `gears` icon on the top bar on the right and click `Site Contents`.
* Click on `SitePages` library icon to navigate to `SitePages` library.
* Click `New -> Wiki Page` to create a classic SharePoint page.
* Enter `HelloWorld` as the page name.
* Click `Create` button to create the web part page.

SharePoint will create your page.

In the Ribbon, click `Insert`, then `Web Part' to open the Web Part Gallery.

In the Web Part Gallery, click on the category `Custom`.

You should see your Hello World web part.

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/webpart-gallery-helloworld.png" alt="web part gallery" />

Select the Hello World web part and click `Add` to add it to the page.

> Make sure you have enabled Chrome to load unsafe scripts. In order to load the scripts hosted in your local machine, we need to let Chrome load unsafe scripts. Click the security icon at the far end of the address bar and then click load unsafe scripts.

You should now see the `HelloWorld` web part we built in Tutorial 2 that retrieves lists from the current site. 

![Hello World web part in classic page](./images/sp-wp-classic-page.png)

<a id="markdown-edit-web-part-properties" name="edit-web-part-properties"></a>
### Edit Web Part Properties
Click the web part edit menu and click on `Edit Web Part' to open the web part Property Pane.

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/edit-webpart-classic-page.png" alt="edit web part" />

As you can see, this is a server-side web part property pane.

However, notice you have an option to configure the properties for your client-side web part.

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/webpart-configure-property-pane.png" alt="configure property pane" />

Click `Configure` button to reveal the new client-side Property Pane for your client-side web part.

This is the same property pane we built and previewed in the workbench. 

Edit the `Description` property and type `Client-side web parts are awesome!`

![Hello World web part in classic page](./images/sp-wp-classic-page-pp.png)

Notice you still have the same behaviors such as a reactive pane where the web part is updated as you type.

Click the `x` icon to close the client-side property pane.

>NOTE: You will need to click the `x` icon several times to close the property pane. This is a known issue. 

Click `Ok' button in the server-side property pane to save and close the web part property pane.

Since this is running in a classic SharePoint page, clicking the `Ok` or `Apply` button will save the web part properties.

In the Ribbon, click `Save` to save the page.

Congratulations! You now have added a client-side web part to a classic SharePoint page. Remember that, you will need to deploy the client-side solution to SharePoint, and add the solution to the site collection.

<a id="markdown-step-6-preview-web-part-in-a-modern-sharepoint-page" name="step-6-preview-web-part-in-a-modern-sharepoint-page"></a>
## Step 6: Preview web part in a modern SharePoint page
Switch to the `gulp server` console window and make sure gulp is still serving your web part, else execute the gulp task to start serving from localhost:

```
gulp serve --nobrowser
```

To create a modern SharePoint page, click on the `gears` icon on the top bar on the right and click `Add a page`

SharePoint will create the page.

![New modern SharePoint page](./images/sp-modern-site-page.png)

Enter `Hello World` as the title of the page.

Click the add (+) icon to reveal the toolbox.

![Moern SharePoint toolbox](./images/sp-modern-page-toolbox.png)

Scroll the toolbox to reveal the `Under Development`. Find your `HelloWorld` web part with `youralias` and click to add it to the page.

You should see your `HelloWebPart` added to your page.

![HelloWorld web part in modern SharePoint page](./images/sp-helloworld-wp-modern-page.png)

Click `Publish` to publish your page.

Congratulations! You now have added a client-side web part to a modern SharePoint page. Remember that, you will need to deploy the client-side solution to SharePoint, and add the solution to the site collection.

<a id="markdown-next-steps" name="next-steps"></a>
## Next Steps

In the next [tutorial](./HelloWorld,-Deploy-to-CDN), we will deploy and load the web part assets from CDN instead of localhost.







