Gets information about the current `displayController` status.

**URL** : `/api/display/`  
**Method** : `GET`  
**Auth required** : NO

## Success Response

**Code** : `200 OK`

**Content example**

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
  "authRequired": true
}
```

## Notes

`authRequired` is initially set to `false` and indicates if POSTing to this endpoint requires the `auth` parameter.

## Addendum
Starting with version 1.1, this endpoint now also allows to only access specific data:  
* `/api/display/tubes`
  * Only return the `tubes` property.  
* `/api/display/indicators`
  * Only return the `indicators` property.
* `/api/display/leds`
  * Only return the LED properties (`leds`, `onboardLed`).