# Quick guide to modules

## Introduction
Radix modules are npm modules that use radix inside radix. 

> The difference between a module you require, like so ``` require("multer") ```, and a radix module is that the node module only exports and does not know of anything happening in radix whereas a radix module shares RCore a global object containing all of radix.

## Importing a radix module 
Go to the ```modules.hook.js``` file you should find: 
```
function* hooks_modules() {
	return {

	}
}
```

The keys of the returned literal object are respectively the name of the module to be added and the value associated to them is an object passed alongside RCore to the module. So for example:
```
function* hooks_modules() {
	return {
		module_name: module_configuration
	}
}
```
or 

```
function* hooks_modules() {
	return {
		gmaps_rmod: {conf1: 42, conf2: 1337}
	}
}
```
That's all folks!
## The module itself
The module must be a npm module with a standard package.json file it must export a minimum of two objects
 1. __DATA
 2. load
### __DATA object
```__DATA``` is an object describing the module and contains 4 obligatory keys :
 1. name
 2. author
 3. version
 4. compatibility
Like so: 
```
{
    name: "module_name",
    version: "1.1.0",
    author: "John Smith",
    compatibility: [
        "2.0.0"
    ]
}
```
### load object
The load object is a function called when radix loads the module it takes two parameters the first is RCore and the second the object passed in the ```modules.hook.js``` file. Like so:
```
function load(rcore, configuration){

};
```
### Access
If these two objects exist and respect the previous exposed rules the module will load in radix and RCore. 
> Inside radix access can be done directly through ```$modules.module_name``` and through Rcore it can be done like this ```rcore.modules.module_name```

> By the way RCore is not only accessible in modules but also in radix contexts. It is contained in a global variable called, wait for it, **radix**
### Example
Module file:
```
module.exports = {
    __DATA: {
        name: "module_name",
        version: "1.1.0",
        author: "John Smith",
        compatibility: [
            "2.0.0"
        ]
    },
    load(radix, configuration){

    },
    square(num){
         return num*num;
    }
};
```
Radix module hook file:
```
function* hooks_modules() {
	return {
		module_name: {}
	}
}
```
Radix start hook file
```
function* hooks_start() {
    console.log($modules.module_name.square(5)) //Will print 25
}
```