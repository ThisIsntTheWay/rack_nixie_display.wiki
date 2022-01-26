Gets the current authentication code.  
**One-time use only**.

**URL** : `/api/auth/`  
**Method** : `GET`  
**Auth required** : NO

## Success Response

**Code** : `200 OK`  
**Content-Type** : `text/plain`

**Content example**

`abcdefghijkl`

## Usage
API endpoints requiring this authentication code expect the `Authentication` header to be present.  
Syntax is as follows:
`"Authentication": "<code>"`

## Notes
This endpoint can only be accessed **once**.  
Once accessed, a flag is set in EEPROM and subsequent accesses will **not** return the code anymore.  
Instead, the endpoint will just return HTTP/403.  

As such, the code must be stored immediately upon retrieval. 

To see the code again, it is necessary to [clear the EEPROM](https://github.com/ThisIsntTheWay/rack_nixie_display/wiki/Usage#factory-reset).  
This will also generate a new code as a result.