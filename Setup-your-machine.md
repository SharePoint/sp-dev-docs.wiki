>This content is **Microsoft confidential** and should not be shared with anyone outside the organization that has the NDA in place with Microsoft.

In order to successfully complete the tutorials, you will need to setup your Mac or PC with the right
tools.

## SharePoint Environment
You will be provided with a demo tenant to work with during the registration. Use that demo tenant to complete the labs and to build, test & validate your web parts.
>To configure your tenant, follow the steps on the ["Setup your SharePoint Tenant"](https://github.com/OfficeDev/SharePointUXFramework/wiki/Setup-SharePoint-Tenant) page.

### Upload SharePoint Workbench 
While we will introduce and talk about the SharePoint Workbench in the tutorials, to get set up, download the [workbench.aspx](https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/workbench.aspx) to your local machine and upload it to the following document library in your site:
* Site Pages
  * `https://yourtenantprefix.sharepoint.com/sites/devkitchen/SitePages/`

> Open the file in RAW format and then right click, choose `Save As` option to save as `workbench.aspx`. 

## Your Alias
In tutorials, you will be asked to enter DevKitchen alias.

Feel free to form an alias based on your first & last name so that it is unique. Please use lower case with no period (.), spaces or special (@, #, $ etc.,) or numeric (1, 2, 3 etc.,) characters or upper case (ABCD etc.,).

A good example of an alias will be:
* jdoe
* johndoe
* johnd

## Mac or PC
You can use a Mac or PC to complete the tutorials.

## Linux
Although not officially tested, you may also develop using a Linux machine. The camel-casing of some filepaths may need to be fixed. You are on the edge here.

## Install Dev Tools

* [git](https://git-scm.com/)
  * Windows Insider Builds
    * If you have the latest Windows Insider Build 14251 or higher and have issues with git, then install 1.9 and reference that in your PATH, and, ensure the 2.x version is not referenced in your PATH variable any more

* [Node.js](https://nodejs.org/en/) Long Term Support (LTS) version
  * **Note**: If you have node.js already installed please check you have the latest version using `node -v`. It should return the current LTS version. At the time of writing this wiki, the LTS version is v4.4.7. You can upgrade node.js by downloading the installer and running it again. 
  * **Note**: If you are using a Mac, it is recommended you use [homebrew](http://brew.sh/) to install node.js. 
  * **Note**: If you have installed node.js by using tools like `brew`, to do a clean install of node.js on your Mac you can follow these [instructions](http://stackoverflow.com/questions/11177954/how-do-i-completely-uninstall-node-js-and-reinstall-from-beginning-mac-os-x). This will remove all the packages from your environment.
 
* Run `npm install -g npm` to upgrade the [npm](https://docs.npmjs.com/getting-started/what-is-npm) tool to the latest version.  (`npm -v` should show `3.10.5` or newer.)

* [Visual Studio Code](https://code.visualstudio.com/)

* Additional tools required if you are in Windows: 
  * [Visual Studio 2015](https://go.microsoft.com/fwlink/?LinkId=691978&clcid=0x409)
  * Latest Visual Studio 2015 Update
    - [Visual Studio Update 3](https://www.visualstudio.com/en-us/news/releasenotes/vs2015-update3-vs)
  * [Node.js Tools for Visual Studio](https://github.com/Microsoft/nodejstools/releases/download/v1.2.Dev-7.20.2016/NTVS.Dev.2016-07-20.VS.2015.msi)
 
* Browser Support
 * Chrome

> It is recommended to set Chrome as your default browser for this lab. Support for Firefox, Microsoft Edge, and Internet Explorer 11 is still in works. It will be available soon after Dev Kitchen.

* Optional Additional Tools
  * [Fiddler](http://www.telerik.com/fiddler) - a powerful tool for inspecting/replaying browser requests
  * [Postman plugin for Chrome](https://www.getpostman.com/docs/introduction) - a useful tool for making REST calls
  * [Cmder for Windows](http://cmder.net/) - if you want an amazing console emulator for Windows.
  * [Oh My Zsh for Mac](http://ohmyz.sh/) - if you want to make your terminal powerful!

## Update NPM Scope
Follow the instructions below to update your NPM scopes to include the private Microsoft packages.

Private packages are not stored in public npm, but instead in Microsoft's internal artifactory instance. Private packages are scoped using `@ms/` prefix which you will use in `import` statements as well as in `package.json` dependency lists.

In order to use private NPM modules, your `.npmrc` file needs to be able to resolve the `@ms` scope to the right artifactory (private npm repository) url with the right auth key. You will need to create the file if it doesn't exist. 
* In Windows:
  *  Create the file in `C:\Users\<username>\.npmrc`
* In Mac:
  *  Create the file in the user's root `~/.npmrc`

Copy the following in the `.npmrc` file by editing it in your favorite Text Editor (Notepad, Visual Studio Code etc.)

	@ms:registry=http://cxovm01.cloudapp.net/artifactory/api/npm/npm-virtual/
	//cxovm01.cloudapp.net/artifactory/api/npm/npm-virtual/:_password=QVA4Z3BHNFlKUkdobXJyZWJkejIzUXVSM1B4
	//cxovm01.cloudapp.net/artifactory/api/npm/npm-virtual/:username=kitchen@microsoft.com
	//cxovm01.cloudapp.net/artifactory/api/npm/npm-virtual/:email=kitchen@microsoft.com
	//cxovm01.cloudapp.net/artifactory/api/npm/npm-virtual/:always-auth=true

You can double check the current configuration by using following command

	npm config list

<!--
> Alternatively you can run the following line to create the .npmrc file. Make sure you are in `C:\Users\<username>`.

        npm config set @ms:registry=http://cxovm01.cloudapp.net/artifactory/api/npm/npm-virtual/ //cxovm01.cloudapp.net/artifactory/api/npm/npm-virtual/:_password=QVA4Z3BHNFlKUkdobXJyZWJkejIzUXVSM1B4 //cxovm01.cloudapp.net/artifactory/api/npm/npm-virtual/:username=kitchen@microsoft.com //cxovm01.cloudapp.net/artifactory/api/npm/npm-virtual/:email=kitchen@microsoft.com //cxovm01.cloudapp.net/artifactory/api/npm/npm-virtual/:always-auth=true

-->

## Install Yeoman and Gulp
Now that you have setup your dev environment, it is time to install [Yeoman](http://yeoman.io/). 
> Yeoman helps you to kickstart new projects, prescribing best practices and tools to help you stay productive.

SharePoint client-side development tools includes a yeoman generator for creating new webparts and reference:
* Common build tools
* Common boilerplate code to help build webparts (base libraries)
* Common playground web site to host their webparts for testing purposes

Use the following console command to install Yeoman and Gulp:

```
npm i -g yo gulp
```
 
## Install Yeoman SharePoint WebPart Generator
 
The Yeoman SharePoint WebPart generator lets you to quickly create a SharePoint Client Side projects with the right toolchain and project structure.
 
Use the following console command to install SharePoint WebPart generator:

As a precautionary step, let us try to uninstall any previous versions of the SharePoint generator:

```
npm uninstall -g @ms/generator-sharepoint
```

Now, install the latest SharePoint generator:

```
npm i -g @ms/generator-sharepoint 
```

<!--
## Turn off the NPM Progress Bar _(Optional)_

If you want to speed up the performances of npm download process, execute this command on the console:

```
npm set progress=false
```

-->
    
You are all set now to build SharePoint client-side solutions!
