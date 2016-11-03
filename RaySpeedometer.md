speedometer with Blur Effects and without indicator.

## simple usage
```java

RaySpeedometer raySpeedometer= (RaySpeedometer) findViewById(R.id.raySpeedometer);

// change speed to 50 Km/h
raySpeedometer.speedTo(50);
```
<img src="https://github.com/anastr/SpeedView/blob/master/images/RaySpeedometer.gif" width="30%" />

you can see all methods And Attributes at [Get Started - Wiki](https://github.com/anastr/SpeedView/wiki/1.-Get-Started).

<img src="https://github.com/anastr/SpeedView/blob/master/images/RaySpeedometer.png" width="30%" />

## special methods

```java
// change the degree between the marks
raySpeedometer.setDegreeBetweenMark(3); //def : 5
// change marks width
raySpeedometer.setMarkWidth(2); //def : 3dp
// change Ray (the lines) color
raySpeedometer.setRayColor(Color.RED);
// set or remove Blur Effects.
raySpeedometer.setWithEffects(false);
// change Background Color of speed text.
raySpeedometer.setSpeedBackgroundColor(Color.RED);
```

## special Attributes

```xml
app:withEffects="false" <!-- def : true -->
app:speedBackgroundColor="#000077"
app:rayColor="#d8ff0000" <!-- def : WHITE -->
app:degreeBetweenMark="7" <!-- def : 5 -->
app:markWidth="5dp" <!-- def : 3dp -->
```