Data is always passed to the Listeners (Middleware, Printer & Actuator) as a void pointer `void*`. 

# Sensor readings & filters

## GPS readings

* Name: EVENT_READ_GPS
* Code: 1
* Data: `gps_data_t*`, can be included from `GPS.h`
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
* Data: `adxl377_data_t*`, can be included from `Accelerometer.h`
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
* Data: `lsm9ds0_data_t*`, can be included from `Magnetometer.h`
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
* Data: `lsm9ds0gyro_data_t*`, can be included from `Gyroscope.h`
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
* Data: `bmp280_data_t*`, can be included from `Barometer.h`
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
* Data: `???*`
```
{
   altitude: ???
   vertical_velocity: ???
}
```
# Notifications
## Apogee
* Name: EVENT_APOGEE
* Code: 16
* Data: `???*`
```
{
    altitude: int32_t *
}
*: Represented in units of 1/100th (for example, 215 represents 2.15)
```
## Main parachute fired
* Name: EVENT_MAIN_FIRED
* Code: 17
* Data: `???*`
```
{
    altitude: int32_t *
}
*: Represented in units of 1/100th (for example, 215 represents 2.15)
```
## Pilot/drogue parachute fired
* Name: EVENT_DROGUE_FIRED, EVENT_PILOT_FIRED
* Code: 18
* Data: `???*`
```
{
    altitude: int32_t *
}
*: Represented in units of 1/100th (for example, 215 represents 2.15)
```
## Sensor initialization successful
* Name: EVENT_SENSOR_INIT
* Code: 19
* Data: `uint8_t` representing the UID of the sensor
## Liftoff
* Name: EVENT_LIFTOFF
* Code: 20
* Data: `???*`
```
{
    altitude: int32_t *
}
*: Represented in units of 1/100th (for example, 215 represents 2.15)
```
## Supersonic started
* Name: EVENT_SUPERSONIC_STARTED
* Code: 21
* Data: `???*`
```
{
    altitude: int32_t, *
    velocity: ???
}
*: Represented in units of 1/100th (for example, 215 represents 2.15)
```
## Supersonic ended
* Name: EVENT_SUPERSONIC_ENDED
* Code: 22
* Data: `???*`
```
{
    altitude: int32_t, *
    velocity: ???
}
*: Represented in units of 1/100th (for example, 215 represents 2.15)
```
# Errors
## Error initializing a sensor
* Name: EVENT_ERROR_SENSOR_INIT
* Code: 33
* Data: `uint8_t` representing the sensor UID
## Error initializing a Printer
* Name: EVENT_ERROR_PRINTER_INIT
* Code: 34
* Data: `Printer*`, a pointer to the Printer that could not be initialized
## Error initializing an Actuator
* Name: EVENT_ERROR_ACTUATOR_INIT
* Code: 35
* Data: `Actuator*`, a pointer to the Actuator that could not be initialized
## Error initializing a Middleware
* Name: EVENT_ERROR_MIDDLEWARE_INIT
* Code: 36
* Data: `Middleware*`, a pointer to the Middleware that could not be initialized
## Error reading a sensor
* Name: EVENT_ERROR_SENSOR_READ
* Code: 37
* Data: `uint8_t` representing the sensor UID
## Error opening the Pilot/Drogue
* Name: EVENT_ERROR_PILOT
* Code: 38
* Data: `???*`
```
{
    altitude: int32_t *
}
*: Represented in units of 1/100th (for example, 215 represents 2.15)
```
## Error opening the Main
* Name: EVENT_ERROR_MAIN
* Code: 39
* Data: `???*`
```
{
   altitude: ???
   vertical_velocity: ??? *
}
*: This data isn't reliable during the descending of the rocket
```
# Sensors UIDs
| Sensor        | UID           | Name  |
| ------------- |:-------------:| -----:|
| GPS      | 0 | SENSOR_GPS |
| Accelerometer      | 1      |   SENSOR_ACCELEROMETER |
| Gyroscope | 2      |    SENSOR_GYROSCOPE |
| Magnetometer | 3 | SENSOR_MAGNETOMETER |
| Barometer | 4 | SENSOR_BAROMETER |