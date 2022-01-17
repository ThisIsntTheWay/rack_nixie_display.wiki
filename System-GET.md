## Get System
Gets various information about the system.

**URL** : `/api/system/`  
**Method** : `GET`  
**Auth required** : NO

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "buildTime": "Dec 31 2021 15:56:25",
  "upTime": "432",
  "ntpSource": "ch.ntp.pool.org",
  "utcOffset": 3600
}
```

## Notes

* `buildTime` is dictated by `__TIME__` and `__DATE__`.
* `uptime` is calculated based on the unix epoch difference between now and the time the system booted.  
  As such, the time is in **milliseconds**.
* Time data is only available if the filesystem was successfully mounted, as it contains configuration data for the NTP client.  
If mounting failed, then everything after `buildtime` will be replaced by a warning message instead.  
The corresponding JSON key is `warn`.
  * This is subject to change.