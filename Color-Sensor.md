The REV Color Sensor V3 uses the I2C bus on the robot.

One is used in code using:
`ColorSensorV3 colorSensor = new ColorSensorV3(PORT)`
Where PORT is a Port enum that has the values of `Port.kOnboard` or `Port.kMXP`


## getColor
Calling `colorSensor.getColor()` returns a `Color` object where the Red, Green, and Blue values are doubles from 0.0 - 1.0.
This method normalizes the raw values from the sensor, making the output fully bright and fully saturated.

## getRed, getGreen, getBlue, getIR
Another method of getting the color values from the sensor are the four separate methods for getting the color channels.
The values returned from this are the raw binary values from the sensor's ADC where the bit resolution is configurable (max is 20 bits).
`getIR` returns the amount of infrared light that is detected by the sensor.

## getRawColor
This packages the seperate values from `getRed`, `getGreen`, `getBlue`, and `getIR` into a `RawColor` object.

## getProximity
This gets the raw 11 bit value from the proximity sensor. The values get higher when the object is closer and lower when the object is farther away.