<!-- TOC depthFrom:1 depthTo:6 insertAnchor:true orderedList:false updateOnSave:false withLinks:true -->

- [Overview](#overview)
	- [TypeScript](#typescript)
	- [Your Choice of Framework](#your-choice-of-framework)
	- [Node Package Manager (npm)](#node-package-manager-npm)
	- [Node.js](#nodejs)
	- [Gulp Task Runner](#gulp-task-runner)
	- [Webpack](#webpack)
	- [Yeoman Generators](#yeoman-generators)
	- [Office UI Fabric React Components](#office-ui-fabric-react-components)

<!-- /TOC -->

<a id="markdown-overview" name="overview"></a>
## Overview

SharePoint Framework, a Page and Part model enables fully supported client-side development for building SharePoint experiences and support for open source tooling. We designed the SharePoint Framework to empower SharePoint developers both inside and outside Microsoft. Microsoft engineers are building modern SharePoint experiences using the SharePoint Framework. You can use the same technology, tools and techniques we use to build more productive experiences and apps that are responsive and mobile-ready from day one. Along with a powerful client-side development stack, SharePoint Framework will help developers build powerful, rich applications and provide an enjoyable web experience for end users that are both intuitive and simple to consume. 

Below are some of the key technologies used in the SharePoint client-side development stack. Getting familiar with the topics below will help you build great solutions that extend SharePoint experiences.

<a id="markdown-typescript" name="typescript"></a>
### TypeScript
TypeScript is the primary language to build SharePoint client-side web parts. TypeScript is a typed superset of JavaScript that compiles to plain JavaScript. SharePoint client-side development tools are built using TypeScript classes, modules and interfaces to help developers build robust client-side web parts. 
Below are some resources to get started with TypeScript:
* [TypeScript Quick Start](https://www.typescriptlang.org/docs/tutorial.html)
* [TypeScript Playground](https://www.typescriptlang.org/play/index.html)
* [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/basic-types.html)
* [Engage with TypeScript Community](https://stackoverflow.com/questions/tagged/typescript)

<a id="markdown-your-choice-of-framework" name="your-choice-of-framework"></a>
### Your Choice of Framework
Client-side web parts should be treated as components that gets dropped in a page. As SharePoint Framework is agnostic of JavaScript framework, you can choose your framework of choice to build your client-side web part. However, it is recommended to choose a JavaScript framework that supports similar component model. Lightweight frameworks such as React, Handlebars and Angular 2 Components all support componentization which are well suited to build client-side web parts.

There are many JavaScript frameworks available to choose but some of the popular frameworks are, but not limited to:
* [React](https://facebook.github.io/react/)
* [AngularJS 1.x](https://docs.angularjs.org/tutorial)
* [AngularJS 2.x](https://angular.io/docs/ts/latest/quickstart.html)
* [Handlebars](http://handlebarsjs.com/)

Since you will be using TypeScript as the primary language, you will need the corresponding TypeScript definitions for the respecive framework. Typings is an open source project that maintains a list of typings for various JavaScript libraries and frameworks. Below are some
resources to get started with typings:
* [DefinitelyTyped](http://definitelytyped.org/)
* [Typings - TypeScript Definition Manager](https://github.com/typings/typings)
* [Example Typings](https://github.com/typings/typings/blob/master/docs/examples.md)

<a id="markdown-node-package-manager-npm" name="node-package-manager-npm"></a>
### Node Package Manager (npm)
[`npm`](https://www.npmjs.com/) is the package manager for JavaScript. It is usually included with Node.js setup. So if you have Node.js installed, chances are you have npm installed as well. SharePoint client-side development tools uses npm as its primary package manager to manage dependencies and other required JavaScript helpers. If you are familiar with NuGet, then you will feel home with npm as they are similar (with respect to package management).

Below are some resources to get familiar with npm:
* [npm documentation](https://docs.npmjs.com/)

<a id="markdown-nodejs" name="nodejs"></a>
### Node.js
Node.js is an open source, cross platform runtime environment for developers to host and serve JavaScript code. As a result, node.js is also used to develop server-side web applications written purely in JavaScript. Node.js ecosystem is tightly coupled with npm package manager and task runners such as gulp (described in the next topic) to provide an efficient environment for building JavaScript based applications. If you are familiar with IIS Express or IIS, then you will find node.js similar but backed by various other tools to simplify client-side development. 
Below are some resources to get familiar with Node.js:
* [Quick Introduction to Node.js](https://nodejs.org/en/about/)
* [Node.js API Reference Documentation](https://nodejs.org/api/)
* [Usage and Example](https://nodejs.org/api/synopsis.html)
* [Node.js at Wikipedia](https://en.wikipedia.org/wiki/Node.js)

<a id="markdown-gulp-task-runner" name="gulp-task-runner"></a>
### Gulp Task Runner
SharePoint client-side development tools use gulp as its task runner which handles build process such as:
* Bundle and minify JavaScript and CSS files.
* Run tools to call the bundling and minification tasks before each build.
* Compile LESS or SASS files to CSS.
* Compile TypeScript files to JavaScript.

Below are some resources to get familiar with gulp:
* [Getting started with Gulp](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md)
* [TypeScript + Gulp](https://www.typescriptlang.org/docs/handbook/gulp.html)
* [Useful articles on Gulp](https://github.com/gulpjs/gulp/blob/master/docs/README.md#articles)

<a id="markdown-webpack" name="webpack"></a>
### Webpack
Webpack is a module bundler that takes your web part files, its dependencies and generates one or more JavaScript bundles so you can load different bundles for different scenarios. 
The development tool chain uses CommonJS to bundle which enables you to define modules and require them where you want to use those modules. And finally, the tool chain uses SystemJS, a universal module loader to load your modules. This benefits the toolchain and runtime in various ways specifically helping to scope your web parts by making sure each web part is executed in its own namespace.

Below are some resources to get familiar with webpack:
* [Webpack Documentation](http://webpack.github.io/docs/what-is-webpack.html)
* [TypeScript + React + Webpack](https://www.typescriptlang.org/docs/handbook/react-&-webpack.html)

<a id="markdown-yeoman-generators" name="yeoman-generators"></a>
### Yeoman Generators
[Yeoman](http://yeoman.io/) helps you to kickstart new projects, prescribing best practices and tools to help you stay productive.

SharePoint Yeoman generator will be available as part of the framework to kickstart new client-side web part projects. Once the project is generator, you can use your choice of IDE like [Visual Studio](https://www.visualstudio.com/products/visual-studio-community-vs) or Code Editors like [Visual Studio Code](https://code.visualstudio.com/) or [Sublime Text](https://www.sublimetext.com/) or [Atom](https://atom.io/).  

Below are some resources to get familiar with Yeoman:
* [Scaffold a web app with Yeoman](http://yeoman.io/codelab/index.html)
* [List of available Yeoman generators](http://yeoman.io/generators/)

Below are some common Yeoman generators that you can try depending on your choice of framework:
* [generator-react-webpack](https://github.com/newtriks/generator-react-webpack)
* [generator-angular](https://www.npmjs.com/package/generator-angular)

<a id="markdown-office-ui-fabric-react-components" name="office-ui-fabric-react-components"></a>
### Office UI Fabric React Components
[Office UI Fabric](http://dev.office.com/fabric) is the UI toolkit for building experiences for Office and Office 365. SharePoint Framework uses Office UI Fabric by default and developers can start using the Office UI Fabric styles and typograhy with very little effort in their solutions. Along with the styles and typography, Office UI Fabric React components, react-based front-end framework, provide a set of building blocks and common controls for building experiences across Office and Office 365.

Office UI Fabric React is a responsive, mobile-first collection of robust components designed to make it quick and simple for you to create web experiences using the Office Design Language. SharePoint Framework uses the Office UI Fabric React components in many places, especially in web part property pane to render different property pane field types like drop down, text field, checkbox etc., 

Below are some resources to get familiar with Office UI Fabric React components:
* [Office UI Fabric React](https://github.com/OfficeDev/office-ui-fabric-react)

[ngOfficeUIFabric](http://ngofficeuifabric.com/) is a similar community driven project that provides native Angular directives for Office UI Fabric components. 








