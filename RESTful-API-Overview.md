This page documents the various API endpoints available on the device.
All POSTs must be done using `content-type` `application/json`.

## Display endpoint
Display endpoint to set various stuff regarding the display.
* [Get display info](https://github.com/ThisIsntTheWay/rack_nixie_display/wiki/Display-GET): `GET /api/display`
* [Set display](https://github.com/ThisIsntTheWay/rack_nixie_display/wiki/Display-POST): `POST /api/display`

## Network endpoint
Network endpoint to set the network configuration of the ESP32.
* [Get network info](https://github.com/ThisIsntTheWay/rack_nixie_display/wiki/Network-GET): `GET /api/network`
* [Set network info](https://github.com/ThisIsntTheWay/rack_nixie_display/wiki/Network-POST): `POST /api/network`

## System endpoint
Various system endpoints.
* [Get system temperature](https://github.com/ThisIsntTheWay/rack_nixie_display/wiki/Temperature-GET): `GET /api/temperature`
* [Get system info](https://github.com/ThisIsntTheWay/rack_nixie_display/wiki/System-GET): `GET /api/system`
* [System control](https://github.com/ThisIsntTheWay/rack_nixie_display/wiki/System-POST): `POST /api/system`

## Authentication
* [Get authentication code](https://github.com/ThisIsntTheWay/rack_nixie_display/wiki/Auth-GET): `GET /api/auth`