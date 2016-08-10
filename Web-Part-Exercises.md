If you have completed the web part tutorials, here are some exercises to get busy building client-side web parts

* Deploy the jQuery web part to SharePoint & CDN, and test it in a classic SharePoint page
* Deploy the Todo web part to SharePoint & CDN, and test it in a classic SharePoint page
* Client Side Web Charts
  * Web part using a JS visualization/graphing library (vis, d3, etc.)
* Web part that allows visitors of a site to leave comments (bonus point if the comments can indexed by search!)
* Org Chart Web Part
* Site Members Web Part
* Build client-side web parts in your preferred framework
  * Angular 1
  * Angular 2
  * Knockout
  * Handlebars
  * You tell me!
* Web part that uses bootstrap for their styling
* YouTube Web part
* Vimeo Web Part

## Sample Web Parts
Browse the Sample Web Parts available in this repo and try to build them on your own.

Just fork the repo to get access to the samples.

Below are the steps to copy the webpart into your 'yo' generated project and make it working:
* After forking the code, copy the webpart you are interested in from 'SharePointUXFramework\src\sampleWebParts' and then paste it into the 'Yo' generated project's 'src\webparts\'.
* Copy the 'shared-utilities' folder to the 'src' folder in the yo project.
* Run gulp
* Don't be scared, you will see a lot (depending on the webpart) errors. Most of them are because of references not being present or installed.
* Run the following on the command prompt > 'npm i -g tsd' (for typescript)
* If you see any errors related to handlebars or hbs references, run the following in your project's command prompt:
   > tsd install handlebars --save
* For any 'require' errors, run the following:
   > tsd install node --save
* If there are any more errors related to any references or dependnicies, try running the related tsd package as above
   and don't try to forget about the '--save' at the end. This will add an entry to your project's tsd.d.ts file in typings folder.

For any further issues, please ask any of the webpart crew in the room.

## Bounty Prizes
We will have bounty prizes all along, so if you complete an exercise or build an awesome web part, make sure you issue a pull request to the repo with your web part. Product group will evaluate the pull requests, changes and pick a winner for the bounty prize!
