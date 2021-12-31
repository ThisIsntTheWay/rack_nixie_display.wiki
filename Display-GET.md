### Get Display
Gets information about the current displayController status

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

`authRequired` is initially set to `false`.  
Once an `auth` URI parameter gets passed to the same endpoint using HTTP/POST, then this value will be set to `true`.