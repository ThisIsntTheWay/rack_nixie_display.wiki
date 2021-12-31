## Get Temperature
Gets information about the *external* temperature sensor.

**URL** : `/api/temperature/`  
**Method** : `GET`  
**Auth required** : NO

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
   "temperatureRaw": "0",
   "temperatureC": "-50.00"
}
```

## Notes

`temperatureRaw` is the raw ADC reading of the ESP32.  
`temperatureC` is calculated using the following formula: `(((tempRaw * 3.3) / 1024.0) -0.5) * 100`