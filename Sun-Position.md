This section contains documentations on scripts and prefabs meant to control the position of the sun within your project.

# Scripts

## SunCalculations.cs

SunCalculations is a collection of calculations used to determine the correct position of the sun based on location and the time of day. It is heavily based on the SunCalc javascript library.

### Usage

This script is used by SunControl.cs to calculate the Azimuth and Altitude of the sun. 

### Functions

#### GetSunPosition
Calculates the sun's position.
```
public Vector2 GetSunPosition(DateTime date, float lat, float lng)
```
**Parameters:**
* `date`: The current date
* `lat`: The latitude of the current location
* `lng`: The longitude of the current location

**Returns:**
* A Vector2 where x represents the Azimuth and y represents the Altitude of the sun.

## SunControl.cs

SunControl is the script used to control the position of the sun at runtime.

### Inspector
These attributes are exposed in the inspector:
* `Latitude`: The latitude of the current location.
* `Longitude`: The longitude of the current location.
* `Date`: The current date. Separated into Day, Month and Year. 
    * For example, 11. Oct 1996 would be input like so: Day=11, Month=10, Year=1996.
* `Time`: The current time. Separated into Hour and Minute. Uses the 24-hour format. 
    * For example, 2:30 PM would be input like so: Hour=14, Minute=30.
* `Sun`: The directional light designated as the sun. The script will control the rotation of this light.
* `Compass`: An optional object designated as a compass. Its rotation around the Y axis will be used as a rotational offset for the sun. In other words, the Compass object's local Z+ axis will be considered to be North for the purpose of sun position calculations.
* `Rotation Offset`: A value between 0 and 360 that will be used to offset the direction of North from the Z+ axis. Only used if `Compass` is not assigned.

### Functions

#### SetDateTime
Sets the new date and time, then updates the sun's position based on it.
```
void SetDateTime(DateTime newDateTime)
```
**Parameters:**
* `newDateTime`: The new date and time

#### SetSunPosition
Update the sun's position based on the date and time.
```
void SetSunPosition(DateTime dateTime)
```
**Parameters:**
* `dateTime`: The date and time

#### SetDayFraction
Linearly interpolates the time of day between 00:00 and 23:59 based on the fraction provided.
Updates sun position.
Accepts values from 0 to 1.
```
public void SetDayFraction(float frac)
```
**Parameters:**
* `frac`: A value between 0 and 1 (inclusive).

## Sun Input Actions

### Move
Advance or reverse time based on whether the input is positive or negative.

Default bindings:
- Negative: Left arrow (Keyboard)
- Positive: Right arrow (Keyboard)

# Prefabs