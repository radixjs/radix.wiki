# Simple setup guide

## Introduction
This is a simple setup guide for RADIX 2.0.0rc.1. Radix is not finished but fully functional for web development. This guide will describe how to setup a hello world and cover some of the many principles that make up Radix.

## Requirements
- NodeJs 7.0
- MongoDB
- BrowserSync
- Gulp
- Nodemon

These can be installed on ubuntu using this script [(found here)](https://github.com/CortneyKnorr/linuxStuff/blob/master/scripts/setup/prepareweb). 

## Setup
Download or ```git clone``` radix. Now we have a local radix that we can use to create your projects. Copy the files from radix into your project folder and then install the dependencies with 
```
npm install
```
This may take a while. we are now ready to start using radix.

## Hello world (well kind of...)
> Radix seperates your project into different folders and the root of your project you should have a folder name sources that contains some sub-folders. The source folder will be called the P.S.D. whereas your project root will be called P.R.D.

In your P.S.D. you should have a folder named hooks this directory (P.H.D) contains files and functions used to interact with Radix. Lets change the start (```start.js```) hook, that looks like this:
```
function* hooks_start() {

}
```
to:
```
function* hooks_start() {
    console.log("Hello world");
}
```

## Let's build our project
We have changed resources in the P.S.D. but we need to launch our app. To do so we need to build-it and then launch it. 
### Building
To build we use Radix's build system

> Radix is composed of two big services the **build-system** and the **server**. The build-system enables you to transform, minify and adapt sources to be used with the server. The server is the actual web server used to serve files. 

In a terminal go into your P.R.D. and use this command
```
gulp build-all
```
Your app is now built.
### Launching
To launch your app you use node like this in your P.R.D.:
```
node launch.js
```
This should start your app and in the terminal display once Radix is loaded ```Hello World```.

## Real web Hello world
Now lets display our Hello world on a web page. 

### The view
Let's go into the views sub-directory (P.V.D) of our P.S.D. We will now create a view by adding into view directory a file named ```hello.pug```.

> Radix uses a language called Pug the documentation can be found [here](https://pugjs.org/api/getting-started.html).

In this file we will add the following lines
```
html
    head

    body
        h1 Hello world!!!
```

### The router (controller)
In your P.S.D. you should have a folder named routers. In this folder create a file called static.router.js (we could simply call it static.js but we add the optional .router. to easily spot it). In this file we add
```
function staticRouter(){
    let router = new RadixRouter;
    let serve = radix.dapis.useful.ehgs.quickRender;

    router.onRoute("/")
        .onGet(serve("hello"))
    ;

    return router;
};
```
This defines a router and at the root of it (```router.onRoute("/")```) we serve the hello.pug file.

### P.H.D. integration
We have created all the elements we need but we have not "registered" them in Radix. To do so we go into our P.H.D. and register our router in the routers hook (routers.js) we change it from: 
```
function* hooks_routers() {
    return {

    };
}

```
to 
```
function* hooks_routers() {
    return {
        "/": staticRouter
    };
}
```
We register our rooter on the root of our web server (```http://localhost:8080/```).
### Build and launch
Let build and launch
```
gulp build-all
node launch.js
```

Check if the page is displayed.

## P.C.D. and settings
In our P.R.D you should have a folder named config this is called the P.C.D. and contains all the configuration files for our projects.
In environments.json you should have all the settings for the server. These settings are associated to an environment. The default environment in Radix is development.

To build for a specific environment
```
gulp build-all --type=[environmentName]
```
Example:
```
gulp build-all --type=production
```

> If in the config file the environment has no associated configuration the default block is used. 