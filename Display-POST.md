### Set Display

Set data for the `displayController`.

**URL** : `/api/display/`  
**Method** : `POST`  
**Auth required** : CONDITIONAL (*see note*)

## Example Body

```json
{
  "indicators": {
    "1": true,
    "2": true
  },
  "tubes": {
    "1": {
      "val": 1,
      "pwm": 255
    },
    "2": {
      "val": 1,
      "pwm": 255
    },
    "3": {
      "val": 5,
      "pwm": 255
    },
    "4": {
      "val": 5,
      "pwm": 255
    }
  },
  "onboardLed": {
    "pwm": 255,
    "mode": 0,
    "blinkAmount": 0
  },
  "leds": 255,
}
```

## Parameters
This endpoint supports authentication:  
To authenticate, supply an auth code using the `auth` URI-parameter, like so:  
`http://.../api/endpoint?auth=<authcode>`

*The authentication code must be an integer larger than `0` and must not exceed the 32 bit limit.*

## Notes

* Authentication is required **only** if an authentication code has been set.  
  * This is not the case if the system has just booted, but it will be once an (ininital) authentication code has been set using the `auth` URI parameter.  
  * To clear the authentication code, the system must be rebooted again.
* The intent of this authentication mechanism is not to offer "true" security, but rather to prevent scenarios where multiple devices might compete over control of the nixie display.  