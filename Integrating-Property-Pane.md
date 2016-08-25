>The SharePoint Framework is currently in Preview, and is subject to change based on customer feedback.  While we’re in preview, SharePoint Framework web parts are not supported for use in production environments.

## Overview

The property pane allows end users to configure the web part with a bunch of properties.  In [Tutorial 1](./HelloWorld-WebPart), you saw the property pane defined in the `HelloWorldWebPart` class. `propertyPaneSettings` property is where we defined the property pane properties.

Below is an example of a property pane in SharePoint:

![Property Pane Example](./images/property-pane-example.png)

Property pane has three key metadata: 
* Pages
* Header
* Groups

Pages provides you the flexibility to separate complex interactions and put them into one or more pages. Pages then contain Header and Groups.

Header allows you to define the title of the property pane and Groups let you define the various sections for the property pane through which you want to group your field sets. 

A property pane should contain a page, an optional header and atleast one group.

Property fields are then defined inside a group. 

## Using property pane

Here is a sample code to initialize and configure property pane in your web part. We create a method of type `IPropertyPaneSettings` and return a collection of property pane page(s).

```ts
protected get propertyPaneSettings(): IPropertyPaneSettings {
  return {
    pages: [
      {
        header: {
          description: strings.PropertyPaneDescription
        },
        groups: [
          {
            groupName: strings.BasicGroupName,
            groupFields: [
              PropertyPaneTextField('description', {
                label: strings.DescriptionFieldLabel
              })
            ]
          }
        ]
      }
    ]
  };
}
``` 
### Property pane fields

The following field types are supported:
* Label
* Textbox
* Multi-line Textbox
* Checkbox
* Dropdown
* Link 
* Slider
* Toggle
* Custom 

The field types are available as modules in `sp-client-platform` and hence requires an import before you can use them in your code:

```ts
import {
  PropertyPaneTextField,
  PropertyPaneCheckbox,
  PropertyPaneLabel,
  PropertyPaneLink,
  PropertyPaneSlider,
  PropertyPaneToggle,
  PropertyPaneDropdown
} from '@microsoft/sp-client-preview';
```

Every field type constructor is defined as follows, taking `PropertyPaneTextField` as an example:

```ts
PropertyPaneTextField('targetProperty',{
  //field properties are defined here
})
```
`targetProperty` defines the associated object for that field type and is also defined in the props interface in your web part.

To assign types to these properties, we define an interface in our web part class that includes one or more target properties.

```ts
export interface IHelloWorldWebPartProps {
    targetProperty: string
}
```

This is then available in your web part using `this.properties.targetProperty`.

```ts
<p class="ms-font-l ms-fontColor-white">${this.properties.description}</p>
```

Once the properties are defined, you can then access them in your web part using the `this.properties.<property-value>`, as we do in the [`render` method of the `HelloWorldWebPart`](./HelloWorld-WebPart#web-part-render):

## Handling field changes

Property Pane has two interaction modes:
* Reactive
* Non-reactive

In reactive mode, on every change, a change event is triggered. Reactive behavior automatically updates the web part with the new values.

While reactive mode suffices many scenarios, at times you will need non-reactive behavior. Non-reactive does not update the web part automatically unless the user confirms the changes.

## Binding a dropdown to a SharePoint list
Here is a way to get a dropdown to be populated with the lists on the current web.  You need to follow tutorial #2 (https://github.com/SharePoint/sp-dev-docs/wiki/HelloWorld,-Talking-to-SharePoint) first.

To populate the choices that the dropdown shows, you work with the IPropertyPaneDropdownOption object.  Add the following type to the `@microsoft/sp-client-preview` imports

```ts
IPropertyPaneDropdownOption
```

Next, add some code to the OnInit base method to grab the list of webs.  Ideally we would only fetch this information if we were in edit mode, but for demonstration purposes, we'll just grab it here.  Note that we don't really want to stop the processing of the webpart based on the return of the list fetch, so we don't return the promise from the REST call.  If we were fetching data that was required to render the actual webpart, it would make more sense to return the promise, and wait for the data to return before continuing with the webpart lifecycle.  What we're doing in this method is populating the key/text pairs to display in the dropdown. 

```ts
private _dropdownOptions: IPropertyPaneDropdownOption[] = [];
public onInit<T>(): Promise<T> {
  this._getListData()
    .then((response) => {

      this._dropdownOptions = response.value.map((list: ISPList) => {
        return {
          key: list.Id,
          text: list.Title
        };
      });
    });
    return Promise.resolve();
}
```

Lastly, we need to update the property pane configuration.

```ts
            PropertyPaneDropdown('test2', {
              label: 'Dropdown',
              options: this._dropdownOptions
            }),
```

## Custom field example
Note - this is still fairly rudimentary


Add the following type to the `@microsoft/sp-client-preview` imports

```ts
PropertyPaneCustomField
```

Add the following field definiton in a **groupFields** array.

```ts 
                PropertyPaneCustomField(undefined, {
                  onRender: this._onPanelCustomControlRender
                })
```


Add the following private method to render the custom control

```ts
private _onPanelCustomControlRender(customDomElement: HTMLDivElement): void {
    customDomElement.innerHTML = '<input id="password" type="password" name="password" class="ms-TextField-field">';
}
```

For now, it is up to you to know what fields your control is representing, and read/write the properties back to the webpart properties when they are changed.
 


