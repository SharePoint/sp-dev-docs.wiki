>This content is **Microsoft confidential** and should not be shared with anyone outside the organization that has the NDA in place with Microsoft.

This tutorial will guide you through building a simple client-side application using the SharePoint client-side development tools.

In this first tutorial, we will focus on the dev tool chain and the process of deploying a client-side application to SharePoint.  Other tutorials will focus more on the capability of the application.

Each step below will build on the previous, so you will need to go through each step one-by-one to successfully complete this lab.

## What's Client-side Application?

Client-side applications are applications where rendering and business logic live in the browser instead of on the server. Contrary to standard SharePoint pages (.ASPX) where rendering code gets executed server-side and the compiled HTML is sent over the wire to the browser, in a client-side application the server simply injects markup and dependencies to .JS libraries. The client then runs these scripts and renders the page. On top of that, in a client-side application SharePoint provides the ability to inject some relevant data for the application into the page response back to the client. The result is that the client is immediately able to consume data that is relevant to the application without making additional HTTP calls.

For DevKitchen, you will be provided with a SharePoint environment to work with some early bits. You cannot use your own Office 365 or on-premises farm environment to build and test client-side applications.

> Although our primary goal is SharePoint Online, for DevKitchen, you will be provided with an on-premises SharePoint environment to work with the early bits.

## Step 1: Setup your dev environment

Follow the instructions [here](https://github.com/OfficeDev/SharePointUXFramework/wiki/Setup-your-machine) if you haven't setup your machine for DevKitchen.

## Step 2: Project Directory

Create a new project directory in your favorite location:

    md helloworld-application
    
Navigate to the project directory:

    cd helloworld-application
    
## Step 3: Create a new Client-side Application project

Create a new application by running the Yeoman SharePoint Generator.

1. Type "**yo**"
2. Choose "**@ms/sharepoint**"
3. Say "**Yes**" to use the current directory ("helloworld-application")
4. **IMPORTANT: When asked for your Dev Kitchen alias, please specify the user part of the account that you were given to access SharePoint.  Do not include the domain portion.  If your name contains a period, use only the part after the period.**  

    For example:

    DEVKITCHENWEB\johndoe ---> **johndoe**

    DEVKITCHENWEB\mr.jones ---> **jones**

    Specifying the alias correctly is important.  Everyone's solutions are uploaded 
    to a common file store, so we will use your alias as a prefix to avoid conflicts with other people's files.

5. Wait for the NPM modules to install.  This will take several minutes.  Don't press any keys in the console window while you're waiting for the NPM modules to install or you may inadvertently select an option in the next step.

   <img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-yeoman.png" width="650" height="400" alt="Yeoman Generator">

6. Choose "**Add a client-side application**"
7. Answer the questions:

  **What is your application display name?**

  *Hello, World!*

  **What is your application description?**

  *Tutorial 1*

  **What is the title of the main page of the application?**

  *Hello, World!*

  **Your application can be based on an ASPX page, or be associated with a SharePoint list**
  **Which would you prefer?**

  *Page-based*

  *NOTE: We will start with the page-based application type for this tutorial. In the next tutorial we will explore the list-based type.*

You can now open the folder using Visual Studio Code or Visual Studio 2015.
    
<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-vscode.png" width="600" height="400" alt="HelloWorld WebPart Project">
     
## Step 4: Packaging the solution file

We're now going to build a solution "**yourname-helloworld-application.spapp**".  To build your solution, type this command:

    gulp package-solution

Since my alias is "bobuser", the output will appear here:

   _helloworld-application\sharepoint\solution\bobuser-helloworld-application.spapp_

This solution will perform the following actions when we deploy it to SharePoint:

* First, it will register your application's manifest, which contains information about where to find your scripts.  To see the manifest, look at this JSON file:

   _helloworld-application\src\helloWorld\HelloWorldApplication.manifest.json_

* Second, since your application is a kind of Client-side Component, it will specify the Component ID (a.k.a. ClientSideApplicationId).  It is the "id" field in the JSON file above.

* Third, it will register Feature XML that will be used to provision a HelloWorld.aspx file.  This is a complex topic, but for now the main thing to know is that the ASPX file comes from this file:

   _helloworld-application\sharepoint\feature_xml\Page\HelloWorld.aspx_

If you open this file, you will find that it references a single codebehind class that will use the instructions in your manifest to render an HTML page that loads your application:

```xml
<%@ Page 
    language="C#" 
    Inherits="Microsoft.SharePoint.WebControls.ClientSidePage, Microsoft.SharePoint, Version=16.0.0.0, Culture=neutral, PublicKeyToken=71e9bce111e9429c" %>
```

## Step 5: Publishing the solution file to the App Catalog

Client-side applications are stored in the App Catalog.  On our Dev Kitchen site, the URL is here (and shared across all users):

https://sharepoint.devkitchenweb.com/sites/DKAppCatalog/AppCatalog

> **TIP:** You should probably create a browser bookmark/favorite to save
> the App Catalog URL.  You'll need it again.  :-)

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-app-catalog.png" width="650" alt="Dev Kitchen App Catalog">

Drag+drop your **bobuser-helloworld-application.spapp** from Step 4 into the browser window for the App Catalog.  Your application will appear in the list:

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-app-catalog2.png" width="650" alt="Dev Kitchen App Catalog">

> NOTE: If you did this before, you may see a notice saying "A file with the same name already exists".
> In that case, click the "**Replace It**" button.  (You do not need to delete the old file
> before copying the new one.)  **Of course, make sure the file you are overwriting has your alias in
> it so that you don't accidentally overwrite someone else's work.**  :-)

Later, we'll see that solutions can contain multiple client-side components (i.e. web parts and applications), along with other SharePoint features (SPFeature) that provision supporting content.  To see the individual components, click on the "Component Manifests" link on the left navigation menu:

https://sharepoint.devkitchenweb.com/sites/DKAppCatalog/Lists/ComponentManifests/

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-app-component-list.png" width="650" alt="Component Manifests List">

Using this screen, you can confirm that your manifest is correct.  

*NOTE: You should not remove items directly from this list.  When you delete the solution from the "Apps for SharePoint" view, an event receiver will automatically remove the items from the Component Manifests list.*

## Step 6: Activating the Feature on your site

Now go to the SharePoint team site that you were assigned for Dev Kitchen.  My URL looks like this:

   https://sharepoint.devkitchenweb.com/sites/BobUser_web/

> Replace BobUser_web with your site collection name, e.g. {alias}_web

***
> **EXTRA STEP (for attendees, this will be done in advance)**
>
> Go to Gear -> Site Settings -> Manage site features, and activate the
> SPFeature called "ClientSideApplications Feature".
***


Click on "Site Contents":

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-addapp.png" width="650" alt="Site Contents">

Note that we've pre-provisioned a "**ClientSidePages**" library for you that initially contains no items.  When we activate our feature, the ASPX file will be inserted there.  To try that, click "**add an app**" and choose "**[alias]-helloworld-application**", then click "**Trust It**":

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-addapp2.png" width="650" alt="Site Contents">

A timer job then runs to provision your feature:

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-addapp3.png" alt="Site Contents">

After it completes, you will see that the "ClientSidePages" library now contains your HelloWorld.aspx file and assigns the "ClientSideApplicationId" column with a component ID:

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-aspx-page.png" alt="Site Contents">

Component IDs are unique GUIDs. Component IDs tells SharePoint (via the "ClientSidePage" class that we saw earlier) to load our scripts on the page.

## Step 7: Loading the page

Next, run "*gulp serve --nobrowser*" in your project folder to start the local web server.  This web server is based on NodeJS and is handy for debugging.  (The "**--nobrowser**" flag prevents the web part designer from being launched, since we're not working with web parts right now.)

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-gulp-serve.png" alt="Gulp Serve">

Now go click on your ASPX file, which should take you to a URL like this:

https://sharepoint.devkitchenweb.com/sites/BobUser_web/ClientSidePages/HelloWorld.aspx

> Replace BobUser_web with your site collection, e.g. {alias}_web

Chrome will initially show a blank page because (for security reasons) it doesn't want to a SharePoint site to load scripts over a non-HTTPS connection (i.e - localhost).  Since we're debugging, it's not a problem for us.  Click the shield icon in your address bar, then click "Load unsafe scripts":

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-unsafe-scripts.png" alt="Enable Chrome to load unsafe scripts">

You should now see our "Hello, world!" application running.  If so, congratulations! 

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-helloworld-page.png" alt="Hello, world!">
*HURRAY!*

> **TIP:** You should probably create a browser bookmark/favorite to save
> your "HellowWorld.aspx" URL.  You'll need it again.  :-)

## Step 8: Live reloading

Now, let's try making a change in Visual Studio or Visual Studio Code. Open this file: 

*src\name-of-your-application\name-of-your-application.ts*

And change these lines in **name-of-your-application.ts**:
```javascript
class HelloWorldApplication extends ClientSideApplication {
  protected onLoad(): void {
    // (perform actions before the page starts rendering)
  }

  protected onRender(): void {
    let helloDiv: HTMLDivElement = document.createElement('div');
    this.domElement.appendChild(helloDiv);
    helloDiv.innerText = 'Hello, world!';
  }
}
```

To create an instance of our Canvas control (imported from "@ms/ms-clientplatform"):

```javascript
class HelloWorldApplication extends ClientSideApplication {
  private _canvas: Canvas;

  protected onLoad(): void {
    // (perform actions before the page starts rendering)
  }

  protected onRender(): void {
    let helloDiv: HTMLDivElement = document.createElement('div');
    this.domElement.appendChild(helloDiv);
    helloDiv.innerText = 'Hello, world!';

    let canvasDiv: HTMLDivElement = document.createElement('div');
    this.domElement.appendChild(canvasDiv);

    this._canvas = new Canvas(canvasDiv, DisplayMode.Edit);
    this._canvas.render();    
  }
}
```
> **TIP:** be sure you don't change the name of the class from what
> that is showed in the example above (`HelloWorldApplication`).

Since "gulp serve" is still running, it will detect that you edited a file and automatically rebuild your project.  After a few seconds, you can press F5 in the browser and see a "+" icon for adding Canvas elements:

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-helloworld-canvas.png" alt="Hello, world! with canvas">

> TROUBLESHOOTING:  Make sure you are using the Chrome web browser, and that it is running on
> the same computer that is running "gulp serve".

## Step 9: Deploying to production (part 1): Specifying the CDN location

In the next tutorial, we will dig deeper into the design and implementation of a serious client-side application.  For now, let's keep going with our "Hello, World!" project and consider how we would release it to production.  For Dev Kitchen, we have provided an Azure Blob Storage account that will host your files.

This is configured in the file **config\upload-cdn.json**, which should look like this:

```javascript
{
  "account": "devkitchen",
  "container": "bobuser-helloworld-application",
  "accessKey": "..."
}
```

The "container" field is important because it specifies the **Azure Storage Container** where your scripts will be uploaded.  You may need to modify the container name if you share your code with other people.

***
> **IMPORTANT:** Each person will create a container for each project that they deploy
>  today.  To avoid confusion with other people's work, the container name is
> is **prefixed with your alias**.  
>
> The container name must only use letters and dashes.  See
> [here](https://msdn.microsoft.com/en-us/library/azure/dd135715.aspx)
> for the exact rules about container naming.
>

The astute reader may recall from Step 4 that our manifest was pointing to localhost.  Let's fix that.  Open this file:

   *helloworld-application\src\helloWorld\HelloWorldApplication.manifest.json*

And change these lines in **HelloWorldApplication.manifest.json**:

```javascript
  "moduleName": "http://localhost:4321/dist/hello-world.bundle.js", 
  "bootstrapModule": "http://localhost:4321/dist/hello-world.config.js",
  "systemJsModule": "http://localhost:4321/dist/system.src.js",
```

...to this (substituting **bobuser-helloworld-application** with your container name):

```javascript
  "moduleName": "https://devkitchen.blob.core.windows.net/bobuser-helloworld-application/dist/hello-world.bundle.js", 
  "bootstrapModule": "https://devkitchen.blob.core.windows.net/bobuser-helloworld-application/dist/hello-world.config.js",
  "systemJsModule": "https://devkitchen.blob.core.windows.net/bobuser-helloworld-application/dist/system.src.js",
```

Don't forget the "https" scheme!  Then open **config/bundle.json** and change this line:

```javascript
  "baseUrl": "http://localhost:4321",
```

...to this (again, substituting **bobuser-helloworld** with your container name):

```javascript
  "baseUrl": "https://devkitchen.blob.core.windows.net/bobuser-helloworld-application/",
```

***
> **BE CAREFUL**
>
> * For the manifest, you MUST have the "dist" folder in your URL.
> * For the bundle.json, you MUST NOT have the "dist" folder in your URL.

***


## Step 10: Deploying to production (part 2): Uploading your scripts

> Stop any **gulp serve** instances running from your project folder

Now we're ready to deploy your scripts to the CDN.  Run "**gulp upload-cdn**" from your project folder.

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-upload-cdn.png" width="650" alt="Uploading to CDN">

To confirm that your scripts were uploaded as expected, install the free 
[Azure Explorer](https://www.red-gate.com/products/azure-development/azure-explorer/) tool.
Click *File -> Add Connection -> Windows Azure* and then choose the option to 
"Connect to Azure with a Storage **Account Name** and an **Access Key**":

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-azure-explorer.png" alt="Hello, world! with canvas">

* For your account name, specify "**devkitchen**".
* For the access key, look at the upload-cdn.json file in your config folder.

Once you've added the connection, your files should appear under the storage container name
that you specified above.  In my case, it's the "**bobuser-helloworld**" folder:

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-azure-explorer2.png" alt="Hello, world! with canvas">

## Step 11: Deploying to production (part 3): Republishing your updated manifest

Lastly, we need to update SharePoint's App Catalog to reflect these changes.  Here is the App Catalog URL again:

https://sharepoint.devkitchenweb.com/sites/DKAppCatalog/AppCatalog

Run "**gulp package-solution**" again, and then drag+drop your **sharepoint\solution\bobuser-helloworld-application.spapp** file into the browser window, and click the "Replace It" button.  Since it is easy to accidentally copy the wrong file, it is also recommended that you click on "Component Manifests" and confirm that the Component Manifest was correctly updated with the CDN path.  (For more details, please revisit Step 4 and Step 5 above.)

Then reopen your application URL.  You will notice some cool things:

* You don't need to run "gulp serve"
* You no longer need to click "Load unsafe scripts" in the address bar
* This URL will work from other computers
* If you have installed any client-side web parts on your site collection, the canvas control will automatically discover them, and you can add them to the page as well.

Great job!

<img src="https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/images/csa-tutorial1-helloworld-page.png" width="650" alt="Dev Kitchen App Catalog">

## Next Steps
This concludes our first lab for building client-side applications.

In the [next lab](https://github.com/OfficeDev/SharePointUXFramework/wiki/Building-a-List-based-Client-side-Application), we will see how to load React and add a Canvas to our project.