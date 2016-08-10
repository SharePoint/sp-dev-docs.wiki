>This content is **Microsoft confidential** and should not be shared with anyone outside the organization that has the NDA in place with Microsoft.

<!-- TOC depthFrom:1 depthTo:6 insertAnchor:true orderedList:false updateOnSave:false withLinks:true -->

* [Overview](#overview)
* [Tutorial Pre-requisites](#tutorial-pre-requisites)
* [Step 1: Project Directory](#step-1-project-directory)
* [Step 2: CDN Configuration](#step-2-cdn-configuration)
* [Step 3: Prepare CDN assets](#step-3-prepare-cdn-assets)
* [Step 4: Upload to CDN](#step-4-upload-to-cdn)
   * [Configuring web part to load from CDN](#configuring-web-part-to-load-from-cdn)
* [Step 5: Deploy the Updated Package](#step-5-deploy-the-updated-package)
   * [Gulp package-solution](#gulp-package-solution)
   * [Upload to App Catalog](#upload-to-app-catalog)
* [Step 6: Test the Web Part](#step-6-test-the-web-part)
   * [Classic SharePoint Page](#classic-sharepoint-page)
   * [Modern SharePoint Page](#modern-sharepoint-page)
* [Next Steps](#next-steps)

<!-- /TOC -->

<a id="markdown-overview" name="overview"></a>
## Overview
In this tutorial, we will deploy the `HelloWorld` web parts to CDN.

<a id="markdown-tutorial-pre-requisites" name="tutorial-pre-requisites"></a>
## Tutorial Pre-requisites
As a pre-requisite, you should have completed the following tutorials before you start this tutorial:
* [Tutorial 1 - HelloWorld Web Part](https://github.com/OfficeDev/SharePointUXFramework/wiki/HelloWorld-WebPart)
* [Tutorial 2 - HelloWorld, Talking to SharePoint](https://github.com/OfficeDev/SharePointUXFramework/wiki/HelloWorld,-Talking-to-SharePoint) 
* [Tutorial 3 - HelloWorld, Serving in Classic SharePoint Page](https://github.com/OfficeDev/SharePointUXFramework/wiki/HelloWorld,-Serving-in-Classic-SharePoint-Page)

Each step below will build on the previous so you will need to go through each step one by one to successfully complete this lab.

<a id="markdown-step-1-project-directory" name="step-1-project-directory"></a>
## Step 1: Project Directory
Switch to console and make sure you are still in the project directory used in Tutorial 1 and 2. 

Else, navigate to your project directory:

```
cd helloworld-webpart
```

If you still have `gulp serve` running, terminate the task by pressing `Ctrl+C`

<a id="markdown-step-2-cdn-configuration" name="step-2-cdn-configuration"></a>
## Step 2: CDN Configuration
Switch to Visual Studio Code and navigate to `HelloWorld` web part project.

Open `upload-cdn.json` in the `config` folder.

This is the file that contains the CDN configuration information. For Dev Kitchen, we already have a default CDN configured.

```javascript
{
  "workingDir": "./deploy/",
  "account": "devkitchen",
  "container": "youralias-helloworld-webpart",
  "accessKey": "56PlUYQQwcI4HO9uN3oSldThBPLLEYo+NiO/p1EjCkz1+ZYhMHZJzMTDDSIdQN4zuu6zlnklRkZv4A18lLgTEw=="
}
```

> Please DO NOT SHARE the CDN settings including the access key. If the access key changes during the day, you will need to update this config to reflect the updated access key.

The `container` defines your CDN folder for this `HelloWorld` project prefixed with your Dev Kitchen alias `yourAlias`.

The `accessKey` is the key that authenticates with the CDN.

`workingDir` is where the script will look for assets to upload to CDN.

The script `upload-cdn` is configured to upload any Azure BLOB/CDN Service. If you have one, you can use it instead of this default CDN. For other CDN providers, you can grab the files from the `deploy` folder and upload them to your preferred CDN provider.

<a id="markdown-step-3-prepare-cdn-assets" name="step-3-prepare-cdn-assets"></a>
## Step 3: Prepare CDN assets
Before uploading the assets to CDN, we first need to build them.

Switch to the console and execute the following `gulp` task:

```
gulp --production
```

This will build the minified assets required to upload to the CDN provider. 

<a id="markdown-step-4-upload-to-cdn" name="step-4-upload-to-cdn"></a>
## Step 4: Upload to CDN
Switch to the console of the `HelloWorld` project directory.

Type the gulp task to upload web part assets to CDN:

```
gulp upload-cdn
```

> Read this wiki page - [Notes on Azure Deployment](https://github.com/OfficeDev/SharePointUXFramework/wiki/Notes-on-Azure-Deployment) - if you want to get familiar with CDN deployment.

The task will upload the web part bundle along with other assets like .js, .css etc.,  to CDN and then give you the CDN URL, which would look like:

```
http://devkitchen.blob.core.windows.net/youralias-helloworld-webpart/
```
> Make sure you replace `youralias` with your Dev Kitchen alias.  

> The CDN URL is case sensitive, so pay attention to case.

![Upload CDN base URL](./images/gulp-upload-cdn.png)

<a id="markdown-configuring-web-part-to-load-from-cdn" name="configuring-web-part-to-load-from-cdn"></a>
### Configuring web part to load from CDN
The `config\write-manifests.json` file is already configured to hold the default CDN location path for your web part bundle.

For DevKitchen, this defaults to the following:

```
{
  "shouldWrapProductionManifestForManifestServer": false,
  "cdnBasePath": "https://devkitchen.blob.core.windows.net/youralias-helloworld-webpart/deploy/"
}
```
If you used your CDN provider, you will need to update the `cdnBasePath` to point to your CDN base path. 

<a id="markdown-step-5-deploy-the-updated-package" name="step-5-deploy-the-updated-package"></a>
## Step 5: Deploy the Updated Package

<a id="markdown-gulp-package-solution" name="gulp-package-solution"></a>
### Gulp package-solution
Since we have now changed the web part bundle, we will need to re-deploy the package to the App Catalog.

Since we are deploying assets to CDN, it is important to let build system to pick the files from `deploy` folder instead of `dist` folder. 

Open `package-solution.json` from `config` folder. This file holds some key configuration for packaging your client-side solution. The property we are interested in is the `manifestMatch` which is currently pointing to your debug version:

```
"manifestsMatch": "dist/**/*.manifest.json"
```

Update the `manifestsMatch` to point to `deploy` folder instead. Copy the following and replace the value in the config file:

```
"manifestsMatch": "deploy/**/*.json"
```

Save the file.

Switch to the console of the `HelloWorld` project directory.

Type the gulp task to package the client-side solution:

```
gulp package-solution
```

This will create the updated client-side solution package in the `sharepoint\solution` folder.

<a id="markdown-upload-to-app-catalog" name="upload-to-app-catalog"></a>
### Upload to App Catalog
Upload or drag & drop the client-side solution package to the App Catalog.

Since we already had deployed the package, you will be prompted asking whether to replace the existing package.

![Replace client-side solution package](./images/sp-app-replace-pkg.png)

Click `Replace It`.

App Catalog will now have the latest client-side solution package where the web part bundle is loaded from the CDN.

This will update all the instances of our `HelloWorld` web part in SharePoint to now fetch the resources from CDN.

<a id="markdown-step-6-test-the-web-part" name="step-6-test-the-web-part"></a>
## Step 6: Test the Web Part

<a id="markdown-classic-sharepoint-page" name="classic-sharepoint-page"></a>
### Classic SharePoint Page
Navigate to the `HelloWorld` web part page we created in the previous tutorial:

```
https://insert-site-url/sites/devkitchen/SitePages/HelloWorld.aspx
```

Your `HelloWorld` web part will now load the web part bundle and other assets from CDN.

Notice you are no longer running `gulp serve` and hence nothing served from `localhost`.

<a id="markdown-modern-sharepoint-page" name="modern-sharepoint-page"></a>
### Modern SharePoint Page
Navigate to the `HelloWorld` modern page we created in the previous tutorial:

```
https://insert-site-url/sites/devkitchen/SitePages/Hello%20World.aspx
```

Your `HelloWorld` web part will now load the web part bundle and other assets from CDN.

Notice you are no longer running `gulp serve` and hence nothing served from `localhost`.

<a id="markdown-next-steps" name="next-steps"></a>
## Next Steps

In the next [tutorial](./jQueryUI-Accordion-WebPart), we will see how to load jQuery, jQuery UI and build a jQuery Accordion WebPart.