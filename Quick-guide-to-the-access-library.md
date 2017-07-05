# Quick guide to the access library

## Explanations

When users authenticate in Radix a user object is added to the request and persists like a session would. This object is of course accessible as follows ``` request.user ``` and will contain the data of our user model defined as follows 
```
{
    username: {type: String, required: true, unique: true},
    password: {type: String, required: true, set: hashingFunction},
    rights: {type: Number, default: 5}
}
```
A username and a password enable identification and the rights field enables restriction.

> By default in radix the lower the rights field is the less he is restricted

## Protecting a ressource or an EHC (Express Handler)

A EHG (Express handler generator) in the access library enables to protect a ressouce or the entirety of the EHC. Lets have a look at this following EHC that simply prepares data in the request and injects the data when rendering a page:
```
router.onGet("/", 
    prepareDataEhg(),
    render("page", r => r.pehData)
);
```
To pretect this EHC simply add a new link (EHG) in the chain (EHC) like this:
```
router.onGet("/",
    $libraries.access.pehgs.restrictTo(3, "/login"), // <---------------------------------------------
    prepareDataEhg(),
    render("page", r => r.pehData)
);
```
This if properly implemented will react if user is not authenticated or has not got the sufficient rights. In this case we restrict to any user with rights inferior or equal to 3 and in the case the user is not we redirect to "/login"

> TO RECAP: $libraries.access.pehgs.restrictTo enables us to protect an EHC. It' s first parameter indicates the rights maximum value and the second the redirection in case of authentication failure. 

## Authenticate a user

With ``` $libraries.access.pehgs.login ``` it is simple to authenticate a user. Use this EHG in a router with the method POST as follows:
```
router.onPost("/login", $libraries.access.pehgs.login())
```
And POST in **"multipart/form-data"** on the route the following data:
```
username -> the users username
password -> the user password
```
Curl example: 
```
curl --request POST \
  --url http://localhost:9500/login \
  --header 'cache-control: no-cache' \
  --header 'content-type: multipart/form-data;' \
  --form username=John \
  --form password=Smith1337
``` 

## Log a user out and delete the request.user object
With ``` $libraries.access.pehgs.logout ``` it is simple to log a user out. Use this EHG in a router as follows:
```
router.onGet("/logout", $libraries.access.pehgs.logout())
```