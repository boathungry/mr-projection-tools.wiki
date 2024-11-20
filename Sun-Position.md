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



## Sun Input Actions

# Prefabs