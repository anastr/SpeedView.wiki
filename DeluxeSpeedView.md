Deluxe speedometer with Blur Effects.

## simple usage
```java

DeluxeSpeedView deluxeSpeedView= (DeluxeSpeedView) findViewById(R.id.deluxeSpeedView);

// change speed to 140 Km/h
deluxeSpeedView.speedTo(140);
```
<img src="https://github.com/anastr/SpeedView/blob/master/images/DeluxeSpeedView.gif" width="30%" />

you can see all methods And Attributes at [Get Started - Wiki](https://github.com/anastr/SpeedView/wiki/Get-Started).

<img src="https://github.com/anastr/SpeedView/blob/master/images/DeluxeSpeedView1.png" width="30%" />
<img src="https://github.com/anastr/SpeedView/blob/master/images/DeluxeSpeedView2.png" width="30%" />

## special methods

```java

// set or remove Blur Effects.
deluxeSpeedView.setWithEffects(false);

// change Background Color of speed text.
deluxeSpeedView.setSpeedBackgroundColor(Color.RED);
```

## special Attributes

```xml

app:withEffects="false" <!-- def : true -->
app:speedBackgroundColor="#000077"

```
