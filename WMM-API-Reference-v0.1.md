
### Overview
* authenticateUser
* getClosestVillage
* heartbeat
* mobileRequest
* registerWell
* w2msms
* wellDump


## authenticateUser

**GET**   `/authenticateUser`   finds all unverified users   
**POST**   `/authenticateUser`   create a new user - defaults to unverified  

Request Model:
```javascript
{  
    "service":"string", //one of 'facebook' or 'twitter'
    "token":"string" //access token from fb or twitter SSO
}
```

**PUT** `/authenticateUser` update the user, set status to verified

Request Model:
```javascript
{
  "user_id":0,  
  "verified":true //this is hardcoded on the server side. Cannot un-verifiy an account
}
```

## getClosestVillage  

_note: there are currently issues with the `GET` method, so we use the `POST` instead._

**POST** `/getClosestVillage` returns closest village from a village id  
Request Model:
```javascript
{
  "well_id":0
}
```  

## heartbeat  

**GET** `/heartbeat` a dummy method for keeping Azure from windozing  

## mobileRequest  

**GET** `/mobilerequest` gets all of the wells and well levels  

**POST** `/mobilerequest` update the well levels for a given well  
Request Model:
```javascript
{
  "wellDepth":0, //in meters
  "timestamp:"string", //eg. "2015-06-19"
  "wellID:0
}
```
  
## registerWell  
_note:_ still in development

**POST** `/registerWell` Register a new well, rain gauge or dam


## w2msms  

**POST** `/w2msms` Receive SMS from way2mint, process, and reply

```javascript
{
  "mobile":0,
  "msg":"string"
}
```


## wellDump  

_deprecated_   
Dump large amounts of well data