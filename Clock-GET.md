*Implemented in version 1.2.*  
Toggles native clock mode.

**URL** : `/api/clock/`  
**Method** : `GET`  
**Auth required** : NO

## Success Response

**Code** : `200 OK`  
**Content-Type** : `text/plain`

**Content example**

`Now active` or `Now inactive`

## Usage
Accessing this endpoint will toggle "clock" mode of the display.

Once in clock mode, the tubes and indicators of the display can no longer be controlled.  
Additionally, GET `/api/display` will show `isClock` in its `status` property.  

In clock mode, the display will blink the middle indicator each second and sync time using timeClient() (thus NTP).   