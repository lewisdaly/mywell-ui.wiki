This page outlines the MyWell SMS Query parameters, and some example queries.

##Notes

Unfortunately the SMS Gateway, Way2Mint, only allows replies to Indian mobile numbers (numbers starting with a 9). This makes testing of the service difficult. 

Messages must also begin with the keyword `SMA`. This is a keyword for W2M, and without it, messages do not pass through.  

The virtual number is **`+91XXXXXXXX`**  

The keyword for all updates is `000`, and for all queries is `999`.
* Any **UPDATE** will begin with **`SMA 000 ...`** 
* Any **QUERY** will begin **`SMA 999 ...`**


##Overview  
* update
  * well
  * dam
  * rain gauge
* query
  * well
  * village
  * postcode

## Update

#well

**UPDATE** `SMA 000 POSTCODE DATE WELL_ID DEPTH`  

Request Parameters
``` sql
POSTCODE: 6 Digit Postcode
DATE: 6 Digit Date, YYMMDD
WELL_ID: 3 Digit well ID, first digit village, 2nd 2 digits well number
DEPTH: 4 digit water table depth, in cm
```

Example Request
``` sql
SMA 000 510934 151125 501 1500 # update well 501 to wt_depth of 1500cm in village with postcode 510934
```

#dam

**UPDATE** `SMA 000 POSTCODE DATE DAM_ID DEPTH`  

Request Parameters
``` sql
POSTCODE: 6 Digit Postcode
DATE: 6 Digit Date, YYMMDD
WELL_ID: 3 Digit well ID, first digit village, 2nd 2 digits well number
DEPTH: 4 digit water table depth, in cm
```

Example Request
``` sql
SMA 000 510934 151125 571 1500 # update DAM 571 to wt_depth of 1500cm in village with postcode 510934
```

#rain gauge

**UPDATE** `SMA 000 POSTCODE DATE RG_ID DEPTH`  

Request Parameters
``` sql
POSTCODE: 6 Digit Postcode
DATE: 6 Digit Date, YYMMDD
RG_ID: 3 Digit Rain Gauge ID, first digit village, 2nd 2 digits well number
DEPTH: 4 digit water table depth, in cm
```

Example Request
``` sql
SMA 000 510934 151125 598 1500 # update well 501 to wt_depth of 1500cm in village with postcode 510934
```

## Query
