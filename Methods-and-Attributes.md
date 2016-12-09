methods for **All Speedometers** :

* [speedTo(int speed)](#speedtoint-speed)
* [speedTo(int speed, long moveDuration)](#speedtoint-speed-long-moveduration)
* [speedPercentTo(int percent)](#speedpercenttoint-percent)
* [setMaxSpeed(int maxSpeed)](#setmaxspeedint-maxspeed)
* [stop()](#stop)
* [realSpeedTo(int speed)](#realspeedtoint-speed)
* [speedUp()](#speedup)
* [slowDown()](#slowdown)
* [setWithTremble(boolean withTremble)](#setwithtrembleboolean-withtremble)
* [setTrembleDegree (float trembleDegree)](#settrembledegree-float-trembledegree)
* [setTrembleDuration (int trembleDuration)](#settrembleduration-int-trembleduration)
* [setTrembleData (float trembleDegree, int trembleDuration)](#settrembledata-float-trembledegree-int-trembleduration)
* [getCorrectSpeed()](#getcorrectspeed)
* [getPercentSpeed()](#getpercentspeed)

### speedTo(int speed)
The base method to move indicator to a specific Speed with default Duration = 2000 ms.<br>
speed should be between `[0, MAX Speed]`.
```java
speedometer.speedTo(44);
```

### speedTo(int speed, long moveDuration)
same `speedTo(int)` with Duration in millisecond.
```java
speedometer.speedTo(44, 3000);
```

### speedPercentTo(int percent)
move indicator to percent value.<br>
percent should be between `[0,100]`.
```java
// to move the indicator to half.
speedometer.speedPercentTo(50);
```

### setMaxSpeed(int maxSpeed)
change max speed.<br>
default : 100.
```java
speedometer.setMaxSpeed(320);
```

### stop()
stop indicator in its degree.
```java
speedometer.stop();
```

### realSpeedTo(int speed)
to make speedometer some real.<br>
when **speed up** : speed value well increase _slowly_.<br>
when **slow down** : speed value will decrease _rapidly_.
```java
speedometer.realSpeedTo(80);
```

### speedUp()
it use realSpeedTo(MAX Speed).
```java
speedometer.speedUp();
```


### slowDown()
it use realSpeedTo(0).
```java
speedometer.slowDown();
```

### setWithTremble(boolean withTremble)
**if true** : the indicator automatically will be increases and decreases `trembleDegree` degree around last speed you set, to add some reality to speedometer.<br>
**if false** : nothing will do.
```java
speedometer.setWithTremble(false);
```

### setTrembleDegree (float trembleDegree)
a degree to increases and decreases the indicator around correct speed.<br>
it should be between `]0, 10]`, else well throw `IllegalArgumentException`.<br>
default : 4.
```java
speedometer.setTrembleDegree(3);
```

### setTrembleDuration (int trembleDuration)
tremble Animation duration in millisecond, should be `> 0 and <= 6000`, else well be ignore.<br>
default : 1000 millisecond.
```java
speedometer.setTrembleDuration(2000);
```

### setTrembleData (float trembleDegree, int trembleDuration)
to set `trembleDegree` and `trembleDuration` at the same time.
```java
speedometer.setTrembleDuration(2, 2500);
```

### getCorrectSpeed()
what is correct speed now.<br>
It will give different results if `withTremble` is running.
```java
float speed = speedometer.getCorrectSpeed();
Log.e("Correct Speed is", speed + "");
```

### getPercentSpeed()
get speed as **percent**, between `[0,100]`.
```java
float speed = speedometer.getPercentSpeed();
Log.e("Percent Speed is", speed + "");
```

***

## Attributes
you can change everything from `xml`.<br>
see this General Attributes for **most Speedometers** : 

```xml

app:unit="m/s" <!-- def : Km/h -->
app:maxSpeed="220" <!-- def : 100 -->
app:minSpeed="-50" <!-- def : 0 -->
app:withTremble="false" <!-- def : true -->
app:withBackgroundCircle="false" <!-- def : true -->
app:speedometerWidth="35dp" <!-- def : 30dp -->
app:indicatorColor="#2b38e6" 
app:centerCircleColor="#b2f941ff" 
app:lowSpeedColor="#58ed21"
app:mediumSpeedColor="#edd029"
app:highSpeedColor="#ec2f33"
app:markColor="#99000000"
app:textColor="#e23900"
app:speedTextColor="#000000"
app="unitTextSize"="12sp"
app="trembleDegree"="8"
app="trembleDuration"="2000"
app="startDegree"="180"
app="endDegree"="360"
app="lowSpeedPercent"="25"
app="mediumSpeedPercent"="75"
app="speedometerTextRightToLeft"="true"

```
