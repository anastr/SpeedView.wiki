## Start and End Degree

you can change the default start degree `135` and End Degree `405` easily.<br>

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/StartEndDegree.png" width="60%" />

in **XML** use `app:startDegree` and `app:endDegree` attributes : 
```xml
<com.github.anastr.speedviewlib.SpeedView
        android:id="@+id/speedView"
        android:layout_width="300dp"
        android:layout_height="wrap_content"
        app:startDegree="180"
        app:endDegree="360" />
```

in **code** use `setStartDegree(int)` and `setEndDegree(int)` methods : 
```java
speedView.setStartDegree(180);
speedView.setEndDegree(270);
```

## Control division of the speedometer

now you can change the long of lowSpeed and mediumSpeed segments.<br>

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/LowMediumPercent.png" width="60%" />

in **XML** use `lowSpeedPercent` and `mediumSpeedPercent` attributes : 
```xml
<com.github.anastr.speedviewlib.SpeedView
        android:id="@+id/speedView"
        android:layout_width="300dp"
        android:layout_height="wrap_content"
        app:lowSpeedPercent="50"
        app:mediumSpeedPercent="75" />
```

in **code** use `setLowSpeedPercent(int)` and `setMediumSpeedPercent(int)` methods : 
```java
speedView.setLowSpeedPercent(25);
speedView.setMediumSpeedPercent(75);
```

## support Right to Left
if you want to add Right to Left language (like Arabic) just use `app:speedometerTextRightToLeft="true"` attribute in **XML**, and `setSpeedometerTextRightToLeft(true)` method in **code**.<br>
look at the text in this image:

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/RightToLeft.png" width="30%" />

## Speedometer Modes
if you want to change indicator's position, or make **semi-circular Gauge** ...., you need to change `speedometerMode`, this image tell you what `speedometerMode` can do:

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/modes.png" />

change `speedometerMode` in **XML**:
```xml
app:speedometerMode="TOP"
```
in the **Code**:
```java
speedometer.setSpeedometerMode(Speedometer.Mode.TOP_LEFT);
```

## Speed Text Position
unit Text always attached to speed Text, you can change position using `speedTextPosition` Attribute, in your **XML**:
```xml
app:speedTextPosition="TOP_LEFT"
```
in the **Code**:
```java
speedometer.setSpeedTextPosition(Speedometer.Position.CENTER);
```
this image show you where could put **speed-unit Text**:

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/speedTextPosition.png" width="60%" />