>This content is **Microsoft confidential** and should not be shared with anyone outside the organization that has the NDA in place with Microsoft.

### The Azure Blob Store
The `@ms/ms-core-build` package also includes tasks to help with deploying source files to an Azure Blob Store, in order to facilitate final deployment of source files to an internet-accessible location. In order to invoke the task, you should issue the command:

`gulp upload-cdn`.

#### Accessing the Blob Store
The URL for accessing files uploaded to the Blob Storage is:
_http://devkitchen.blob.core.windows.net/{CONTAINER}/_

#### Configuration
The configuration for the upload-cdn task is stored in `/config/upload-cdn.json`. The schema for this file is as follows:

```javascript
export interface IUploadOptions {
  account: string;
  container: string;
  accessKey: string;
  workingDir: string;
  uploadPath: string;
}
```

* **account** is the name of the Azure Blob Storage instance
* **container** is the name of the container to upload source files to. This should include your alias and be unique across projects.
* **accessKey** is the Azure Primary Access Key or SAS Key which provides authentication
* **workingDir** is the directory to search for source files in. It defaults to `./dist/`
* **uploadPath** is the glob which defines which files should be uploaded to the CDN `**/*.*`

#### Default Configuration
```javascript
{
  "account": null,
  "container": null,
  "accessKey": null,
  "workingDir": "./dist/",
  "uploadPath": "**/*.*"
}
```