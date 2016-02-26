### # MyWell Version 0.2 Updates

_Note: this spec document also outlines changes for the server side - which is currently being managed and hosted with Azure MBaaS._

Proposed Changes: (in order of priority)  

### MyWell Server:
* **`0.2.S1`** Allow users to send multiple queries over text message
* **`0.2.S2`** Allow for sending **rain levels** and **dam monitoring**
* **`0.2.S3`** Add query by postcode
* **`0.2.S3`** Improve query feedback and error handling

### MyWell Client:
* **`0.2.C1`** Allow For sending **rain levels** and **dam monitoring**
* **`0.2.C2`** Minimize data usage and allow for offline caching of well level submissions
* **`0.2.C3`** Allow users to insert new wells/rain gauges/dams
* **`0.2.C4`** Localise into Hindi
* **`0.2.C5`** Update the App Icon to the MARVI umbrella


### `0.2.S1` Allow users to send multiple queries over text message  
Currently, only one query can be sent over text message at a time. This update would allow users to send multiple queries in one text message. Each message could be delimited with a  special character. eg. **!**. One proposal was to use the keyword: **999**, but this may clash or become confusing as there are already a lot of numbers in the message.


### `0.2.S2` Allow for sending **rain levels** and **dam monitoring**  
The service currently supports submitting water table depth, but we would like to add the monitoring of rain gauges and stop dams to the service for both SMS and on the App.  

The proposed coding scheme for `well_id/dam_id/rain_id` is as follows:  
> 
`0-69 wells`  
`70-89 dams`  
`90-99 rain gauges`  
>

With the village id as the prefix.

For example, the value **207** is **well 07** in **village 2**  
and **590** is **rain gauge 90** in **village 5**

We will also have to specify the SMS query parameters for each of these. 
**This may require an update to the database schema as well!**

### `0.2.S3` Add query by postcode  
When a user queries the service, they can currently request information based on a **complete well_id**, eg. **502** or a **village id**, eg. **5**.  

This feature would add a query for an entire village - returning the `current average wt_depth`, `last month average wt_depth` and `last year wt_depth`. We will also want to add the rain gauges and dams to this as well.  
  
_**Note:** we will also need to optimise this query - as returning values from 1 year or 1 month ago, and averaging them is quite expensive. One possible way to do this is **pre-load** the averages for each well per month_


### `0.2.S3` Improve query feedback and error handling

The error handling is quite minimal at the moment. This feature would improve the responses to users when a query is invalid, and give them suggestions to improve their query and try again.  


### `0.2.C1` Allow For sending **rain levels** and **dam monitoring**

### `0.2.C2` Minimize data usage and allow for offline caching of well level submissions

### `0.2.C3` Allow users to insert new wells/rain gauges/dams

### `0.2.C4` Localise into Hindi

### `0.2.C5` Update the App Icon to the MARVI umbrella




