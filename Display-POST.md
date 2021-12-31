Set data for the `displayController`.

**URL** : `/api/display/`  
**Method** : `POST`  
**Auth required** : CONDITIONAL (*see "Authentication"*)

## Example Body

```json
{
  "indicators": {
    "1": true,
    "2": false
  },
  "tubes": {
    "1": {
      "val": 1,
      "pwm": 255
    },
    "2": {
      "val": 1,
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

## Usage
This endpoint only accepts `POST` requests using the `application/json` content header.  
Failure to provide this header will result in a `404` status code.

Not all parameters must be supplied when POSTing to the endpoint.  
Only the parameters specified in your body will be changed, preserving others.

*There is no way to "clear" settings as the system will either supplement them with fallback values or just ignore them otherwise.*

### Parameters
Below is a list of all parameters that can be presented in the request body:

#### `tubes`
Controls the IN-4 tubes.  

**Payload**
```json
"tubes": {
  "<tubeIndex>": {
    "val": <int>,
    "pwm": <int>
  }
}
```
* `tubeindex`(`int`)
  * Which tube to address (left to right).
    * Must be between `1` and `4`.
* `val`(`int`)
  * The number to display on the tube.
    * If this number exceeds `9`, the tube will be turned off instead.`.
* `pwm` (`int`)
  * Brightness of the tube.
    * Must be an 8-bit number whereas `255` is the maximum.

#### `indicators`
Controls the INS-1 tubes.  

**Payload**  
```json
"indicators": {
  "<indicatorIndex>": <state>
}
```
* `indicatorIndex` (`int`)
  * Which indicator tube to address (left to right).
    * Must be between `1` and `2`.
* `state` (`bool`)
  * If the indicator should light up or not.
    * `true` > turn on
    * `false` > turn off

#### `onboardLed`
Controls the onboard LED next to the ESP32.  

**Payload**
```json
"onboardLed": {
  "pwm": <int>,
  "mode": <int>,
  "blinkAmount": <int>
}
```
* `pwm` (`int`)
  * Brightness of the LED.
    * Must be an 8-bit number whereas `255` is the maximum.
* `mode` (`int`)
  * What mode the LED should light up as.
    * `0` > Steady light
    * `1` > Pulsate
    * `2` > Blinking `blinkAmount`
  * If `mode` is neither of these values, it will default to mode `0`.
* `blinkAmount` (`int`)
  * Amount of times the LED should blink.
    * Must be between `1` and `8`.
    * Only applicable if `mode` is set to *blinking*.

#### `leds`
Controls the LEDs beneath the IN-4 tubes.  

**Payload**
```json
"leds": <pwm>
```
* `pwm` (`int`)
  * Brightness of the LEDs.
    * Must be an 8-bit number whereas `255` is the maximum.

## Authentication
This endpoint has a conditional authentication mechanism:  
To authenticate, supply an auth code using the `auth` URI-parameter, like so:  
`http://.../api/endpoint?auth=<authcode>`

*The authentication code must be an integer larger than `0` and must not exceed the 32 bit limit.*

* Authentication is required **only** if an authentication code has been set.  
  * This is not the case if the system has just booted, but it will be once an (ininital) authentication code has been defined using the `auth` URI parameter.  
    * This code cannot be changed once set.
  * To clear the authentication code, the system must be rebooted again.
* The intent of this authentication mechanism is not to offer "true" security, but rather to prevent scenarios where multiple
*  devices might compete over control of the nixie display.  

Invalid authentication attempts will be met by a `403` response and an appropriate error message.

## Error handling
The whole reuqest body gets validated once received by the system.  
If a parameter or value violates the authentication set as dictated by the system, the whole request gets discarded and will instead return a `400` response.
