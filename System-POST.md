**URL** : `/api/system/`  
**Method** : `POST`  
**Auth required** : NO

## Example Body

```json
{
  "doReboot": true
}
```

## Usage
This endpoint only accepts `POST` requests using the `application/json` content header.  
Failure to provide this header will result in a `404` response.

Not all parameters must be supplied when POSTing to the endpoint.  

### Parameters
Below is a list of all parameters that can be presented in the request body:

#### `doReboot`
Executes a system reboot. 

**Payload**
```json
"doReboot": <bool>
```
* `doReboot` (bool)
  * If set to`true`, the system will reboot.