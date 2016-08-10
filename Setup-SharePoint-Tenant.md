You will be provided with details about your SharePoint tenant to use for this DevKitchen. In order to get ready to build/hack web parts, you will need to perform the following steps in your tenant logged in as the tenant administrator.

## Create app catalog site
We will need to setup app catalog so we can upload and deploy client-side solutions. Follow the steps below to create the app catalog.

Navigate to SharePoint Admin Center by typing the following URL in your browser.

>Replace `yourtenantprefix` with the SharePoint tenant prefix provided to you.

```
https://yourtenantprefix-admin.sharepoint.com
```

In the left sidebar, click on the `apps` menu item and then click on `App Catalog`.

Click `OK` button to create a new app catalog site.

In the next page, enter the following details:
* **Title**: App Catalog
* **Web Site Address _suffix_**: apps
* **Administrator**: Type `admin` and click the resolve button to resolve the username

Click `OK` button to create the app catalog site.

SharePoint will now create the site and you will be able to see its progress in the SharePoint admin center. Once the site is created, you can browse to your app catalog via the following URL:

>Replace `yourtenantprefix` with the SharePoint tenant prefix provided to you.

```
https://yourtenantprefix.sharepoint.com/sites/apps
```

## Create a new site collection
Lets create a new site collection where we will be working for this DevKitchen. While we create one for now, you can create more if needed.

In the SharePoint ribbon, click `New->Private Site Collection`

In the dialog, enter the following:
* Title: Dev Kitchen
* Web Site Address suffix: devkitchen
* Administrator: Type `admin` and click the resolve button to resolve the username

Click `OK` button to create the site collection.

SharePoint will now create the site and you will be able to see its progress in the SharePoint admin center. Once the site is created, you can browse to your app catalog via the following URL:

```
https://yourtenantprefix.sharepoint.com/sites/devkitchen
```

### Verify site for new features
Navigate to the site collection create above:

```
https://yourtenantprefix.sharepoint.com/sites/devkitchen
```

Click on the `gears` icon and click on `Add a page`.

You should see the modern page load.

#### Verification failed
>Please note that you will need a Windows PC with administrator rights to complete this operation.

If you are not getting a modern page, then your tenant might not have received the new updates. In order to get the new features, you will need to execute a PowerShell script to enable those new features. Follow the steps below to do so:

Download and install [SharePoint Online Management Shell](https://www.microsoft.com/en-us/download/details.aspx?id=35588).

Download the PowerShell script available here in the repo: [EnableNewSitePagesExperienceFeature.ps1](https://github.com/OfficeDev/SharePointUXFramework/blob/master/assets/EnableNewSitePagesExperienceFeature.ps1)

>Open the file in RAW format and then right click, choose `Save As` option to save as `EnableNewSitePagesExperienceFeature.ps1`.

Click `Start -> All Programs -> SharePoint Online Management Shell`.

In the management shell, navigate to the folder where you saved the `EnableNewSitePagesExperienceFeature.ps1`, and then execute the following commands line by line:

>Replace `yourtenantprefix` with the SharePoint tenant prefix provided to you.

```
. .\EnableNewSitePagesExperienceFeature.ps1 
Enable-NewSitePagesExperienceFeature -WebUrl "https://yourtenantprefix.sharepoint.com/sites/devkitchen"
```

It will prompt for credentials. Enter your tenant administrator credentials and login.

After completion of the script, you can go to your site collection and verify if you are able to create a new modern SharePoint page.
