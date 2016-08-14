>This content is **Microsoft confidential** and should not be shared with anyone outside the organization that has the NDA in place with Microsoft.

## Overview
In this tutorial, we will continue with the web part project we created in the previous tutorial [HelloWorld Web Part](https://github.com/OfficeDev/SharePointUXFramework/wiki/HelloWorld-WebPart)

Each step below will build on the previous so you will need to go through each step one by one to successfully complete this lab.

## Step 1: Project directory
You should still have the `gulp serve` command running in your console.

If not, navigate to your `helloworld-webpart` project directory and in the console run `gulp serve`:

```
cd helloworld-webpart
gulp serve
```

## Step 2: Getting access to SharePoint page context
When the workbench is hosted locally, you do not have the SharePoint page context. This enables you to test your web part in many different ways. For example, you can concentrate on building the web part's UI and use mock data to simulate SharePoint interaction when you don't have the SharePoint context.

However, when the workbench is hosted in SharePoint, you get access to the page context which provides various key properties, such as:
* Web title
* Web absolute URL
* Web server-relative URL
* User login name

You can get access to the page context using the following variable in your web part class:

```ts
this.context.pageContext
```
Once you have access to the page context, you can get access to various properties such as:
* site
* web
* user
* cultureInfo

Switch to Visual Studio code and open `src\webparts\helloWorld\HelloWorldWebPart.ts`

Inside the `render` method, replace the `innerHTML` code block with the following:

```ts
    this.domElement.innerHTML = `
      <div class='${styles.helloWorld}'>
        <div class='${styles.container}'>
          <div class='ms-Grid-row ms-bgColor-themeDark ms-fontColor-white ${styles.row}'>
            <div class='ms-Grid-col ms-u-lg10 ms-u-xl8 ms-u-xlPush2 ms-u-lgPush1'>
              <span class='ms-font-xl ms-fontColor-white'>Welcome to SharePoint!</span>
              <p class='ms-font-l ms-fontColor-white'>Customize SharePoint experiences using Web Parts.</p>
              <p class='ms-font-l ms-fontColor-white'>${this.properties.description}</p>
              <p class='ms-font-l ms-fontColor-white'>Loading from ${this.context.pageContext.webAbsoluteUrl || 'localhost'}</p>
              <a href='https://github.com/OfficeDev/SharePointUXFramework/wiki' class='ms-Button ${styles.button}'>
                <span class='ms-Button-label'>Learn more</span>
              </a>
            </div>
          </div>
      </div>
    </div>`;
```

Notice how we are using `${ }` to output the variable's value in the HTML block.

We have added an extra HTML `p` tag to display URL of the site. 

Save the file. The `gulp serve` command which should still be running in your console will detect this save operation and:
* Build and bundle the updated code automatically
* Refresh your local workbench page (as the web part code needs to be reloaded)

> Keep the console window and VS Code side by side to see gulp automatically compile as you save the file in the VS Code.

In your browser, navigate to the `workbench.html` running locally. If you have already closed the tab, the URL is:

```
http://localhost:4321/temp/workbench.html
```

You should see the following in the web part:

![SharePoint page context in localhost](./images/sp-mock-localhost-wp.png)

Since you are browsing locally, you are seeing `localhost` as the site URL. 

## Step 3: Define list model
Lets define our models before proceeding. As we will retrieve the lists, we need two models. 

Switch to Visual Studio Code and navigate to `src\webparts\helloWorld\HelloWorldWebPart.ts`

Define the following `interface` models just above `IHelloWorldWebPartProps' interface.

```ts
export interface ISPLists {
  value: ISPList[];
}

export interface ISPList {
  Title: string;
  Id: string;
}
```

The `ISPList` holds the SharePoint list info we are connecting to. 

Save the file.

## Step 4: Retreive lists from mock store
As we are working in local environment, we need to build a mock client that returns mock data. 

### Build the MockHttpClient
Create a new file inside `src\webparts\helloWorld\`folder called `MockHttpClient.ts`

Copy the following code into `MockHttpClient.ts`

```ts
import { ISPList } from './HelloWorldWebPart';

export default class MockHttpClient {

    private static _items: ISPList[] = [{ Title: 'Mock List', Id: '1' }];

    public static get(restUrl: string, options?: any): Promise<ISPList[]> {
      return new Promise<ISPList[]>((resolve) => {
            resolve(MockHttpClient._items);
        });
    }
}
```

Save the file.

Things to note in the code above:
* Notice the `import` statement. As there are multiple `exports` in the `HelloWorldWebPart.ts`, we specify which one to import using `{ }`. In this case, we are interested only with the data model `ISPList`.
* You do not need to type the file extension when importing from the default module which in our case is the `HelloWorldWebPart`. 
* We export the `MokcHttpClient` class as a default module which will enable us to import in other files.
* We build and return the initial `ISPList` mock array.

### Method to retrieve mock data
We can now use the `MockHttpClient` class we defined above in our `HelloWorldWebPart` class.

To do so, we first need to import the `MockHttpClient` module.

Copy the following code just below `import strings from './loc/Strings.resx';`

```ts
import MockHttpClient from './MockHttpClient';
```
 
Add the following private method to mock list retrieval inside the `HelloWorldWebPart` class in `HelloWorldWebPart.ts`.

You can add this method just after the `render` method in the class:

```ts
private _getMockListData(): Promise<ISPLists> {
    return MockHttpClient.get(this.host.pageContext.webAbsoluteUrl).then(() => {
        const listData: ISPLists = {
            value:
            [
                { Title: 'Mock List 1', Id: '1' },
                { Title: 'Mock List 2', Id: '2' },
                { Title: 'Mock List 3', Id: '3' }
            ]
            };

        return listData;
    }) as Promise<ISPLists>;
}
```

Save the file.

## Step 5: Method to render lists information

### HostType Module
SharePoint Workbench gives you the flexibility to test web parts in your local environment and from a SharePoint site. SharePoint Framework aids this capability by helping you understand which environment your web part is running from using the `HostType` module. 

To use the module, you first need to import `HostType` module from `@microsoft/sp-client-preview`. Add it to the `import` section at the top as shown below:

```ts
import {
  BaseClientSideWebPart,
  IPropertyPaneSettings,
  IWebPartContext,
  IWebPartData,
  PropertyPaneTextField,
  PropertyPaneCheckbox,
  PropertyPaneDropdown,
  PropertyPaneToggle,
  HostType
} from '@ms/sp-client-platform';
```

Add the following private method inside the `HelloWorldWebPart` class to call the respective methods to retrieve list data:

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
    }
}
```

Things to note in the `_renderListAsync` method:

* hostType
  * The `hostType` property will help you check if you are in a local test environment or SharePoint environment.
  * As of this version, `HostType.TestPage` refers to the workbench hosted locally and `HostType.ModernPage` refers to the workbench hosted in SharePoint.
  * Depending on where your workbench is hosted, we call the respective methods.

Save the file.

### renderList Method
Now its time to render the list data with the value fetched from the REST API.

Add the following private method inside the `HelloWorldWebPart` class:

```ts
private _renderList(items: ISPList[]): void {
    let html: string = '';
    items.forEach((item: ISPList) => {
        html += `
        <div>
            <div>
                <span>${item.Title}</span>
                <span> ${item.Id} </span>
            </div>
        </div>`;
    });

    this.domElement.innerHTML += html;
}
```

Save the file.

## Step 7: Retrieve list data
Navigate to the `render` method and copy the following at the end of the `render` method:

```ts
this._renderListAsync();
```

The final code should look like this:

```ts
public render(mode: DisplayMode, data?: IWebPartData): void {
this.domElement.innerHTML = `
    <div class='${styles.helloWorld}'>
    <div class='${styles.container}'>
        <div class='ms-Grid-row ms-bgColor-themeDark ms-fontColor-white ${styles.row}'>
        <div class='ms-Grid-col ms-u-lg10 ms-u-xl8 ms-u-xlPush2 ms-u-lgPush1'>
            <span class='ms-font-xl ms-fontColor-white'>Welcome to SharePoint!</span>
            <p class='ms-font-l ms-fontColor-white'>Customize SharePoint experiences using Web Parts.</p>
            <p class='ms-font-l ms-fontColor-white'>${this.properties.description}</p>
            <p class='ms-font-l ms-fontColor-white'>Loading from ${this.host.pageContext.webAbsoluteUrl || 'localhost'}</p>
            <a href='https://github.com/OfficeDev/SharePointUXFramework/wiki' class='ms-Button ${styles.button}'>
            <span class='ms-Button-label'>Learn more</span>
            </a>
        </div>
        </div>
    </div>
</div>`;

this._renderListAsync();
}
```

Save the file.

Notice in the `gulp serve` console window that it rebuilds the web part code. Make sure you don't see any errors.

Switch to your local workbench and add the HelloWorld web part.

You should see the mock data returned:

![Render lists data from localhost](./images/sp-lists-render-localhost.png)

Switch to workbench hosted in SharePoint, refresh the page and add the HelloWorld web part.

You should see lists returned from the current site:

![Render lists data from SharePoint](./images/sp-lists-render-spsite.png)

## Next Steps

Switch to the console and stop `gulp serve`. Just press `Ctrl+C` to terminate the gulp task.

In the next [tutorial](./HelloWorld,-Serving-in-SharePoint-Page), we will deploy and preview the `HelloWorld` web part in a Classic SharePoint server-side page.