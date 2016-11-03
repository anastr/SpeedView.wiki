amazing speedometer.

## simple usage
```java

AwesomeSpeedometer awesomeSpeedometer= (AwesomeSpeedometer) findViewById(R.id.awesomeSpeedometer);

// change speed to 50 Km/h
awesomeSpeedometer.speedTo(50);
```
<img src="https://github.com/anastr/SpeedView/blob/master/images/AwesomeSpeedometer.gif" width="30%" />

you can see all methods And Attributes at [Get Started - Wiki](https://github.com/anastr/SpeedView/wiki/Get-Started).

<img src="https://github.com/anastr/SpeedView/blob/master/images/AwesomeSpeedometer.png" width="30%" />

## special methods

```java
// change ring color, have fun with this method
awesomeSpeedometer.setSpeedometerColor(Color.RED);
// change Triangles Color (around the speedometer)
awesomeSpeedometer.setTrianglesColor(Color.GREEN);
// change center indicator width (center triangle)
awesomeSpeedometer.setIndicatorWidth(15);

```

## special Attributes

```xml
app:speedometerWidth="70dp" <!-- def : 60dp -->
app:indicatorWidth="#30dp" <!-- def : 25dp -->
app:speedometerColor="#ef3737"
app:trianglesColor="#25b9b4"
```
