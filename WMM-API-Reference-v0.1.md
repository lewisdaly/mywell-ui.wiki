
### Overview
* /authenticateUser
* /getClosestVillage
* /heartbeat
* /mobileRequest
* /registerWell
* /w2msms
* /wellDump


## authenticateUser

**GET**   `/authenticateUser`   finds all unverified users   

Example Response:
```javascript
{
 [
  "user_id":56789,
  "user_name":"L. Skywalker",
  "verified":false,
  "service":"facebook"
 ],
 ...

}
```

**POST**   `/authenticateUser`   create a new user - defaults to unverified  

Request Model:
```javascript
{  
    "service":"string", //one of 'facebook' or 'twitter'
    "token":"string" //access token from fb or twitter SSO
}
```

Example Response:
```javascript
{
  "user_id":12345,
  "user_name":"Boba Fett",
  "verified":true,
  "service":"facebook"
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

Example Response: 
```javascript
{
  "user_id":12345,
  "user_name":"Boba Fett",
  "verified":true,
  "service":"facebook"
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
Example Response:
```javascript
{
  "current_depth":12.3, //in m
  "last_month_depth":15.3,
  "last_year_depth":14.4
}
```

## heartbeat  

**GET** `/heartbeat` a dummy method for keeping Azure from windozing  

Example Response:  
```javascript
{
  "message":"Boom Boom"
}
```
## mobileRequest  

**GET** `/mobilerequest` gets all of the wells and well levels  

Example Response:

```javascript
{
  [
    "Column13": 101,
    "ELEVATION_m": 429.3699951171875,
    "ID": 101,
    "LAT_DECIMAL": 207,
    "LAT_DEGREE": 24,
    "LAT_MINUTE": 35,
    "LAT_SECOND": 35,
    "LNG_DECIMAL": 911,
    "LNG_DEGREE": 74,
    "LNG_MINUTE": 11,
    "LNG_SECOND": 53,
    "TOT_WELL_DEPTH_m": 21.950000762939453,
    "T_STAMP": "Fri Aug 28 2015 09:30:00 GMT+0930 (ACST)",
    "postcode": "313603",
    "village_name": "Badgaon",
    "well_owner": "Bagdi Ram s/o Kajod Ji"
  ],
  ...
}
```

**POST** `/mobilerequest` update the well levels for a given well  
_note: this probably should be a PUT request_  
  
Request Model:
```javascript
{
  "wellDepth":0, //in meters
  "timestamp":"string", //eg. "2015-06-19"
  "wellID":0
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