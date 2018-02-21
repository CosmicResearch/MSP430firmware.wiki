# Sensor readings & filters

## GPS readings

* Name: EVENT_READ_GPS
* Code: 1
* Data:
```
{
    altitude: int32_t, *
    latitude: uint32_t, **
    longitude: uint32_t, **
    latitudeChar: char,
    longitudeChar: char,
    fix: uint8_t ***
}
*: Represented in units of 1/100th (for example, 215 represents 2.15)
**: Represented in units of 1/1000000th
***: Represents a boolean value, 0 is false, otherwise true
```
## Accelerometer readings

* Name: EVENT_READ_ACCELEROMETER
* Code: 2
* Data:
```
{
    _chanx: int16_t,
    _chany: int16_t,
    _chanz: int16_t
}
```
## Magnetometer readings

* Name: EVENT_READ_MAGNETOMETER
* Code: 3
* Data:
```
{
    x: int16_t,
    y: int16_t,
    z: int16_t
}
```
## Gyroscope readings

* Name: EVENT_READ_GYROSCOPE
* Code: 4
* Data:
```
{
    x: int16_t,
    y: int16_t,
    z: int16_t
}
```
## Barometer readings

* Name: EVENT_READ_BAROMETER
* Code: 5
* Data:
```
{
    pressure: int32_t,
    temperature: int32_t,
    altitude: int32_t *
}
*: Represented in units of 1/100th (for example, 215 represents 2.15)
```
## Kalman readings

* Name: EVENT_READ_KALMAN
* Code: 6
* Data:
```
{
   altitude: ???
   vertical_velocity: ???
}
```