# support Right to Left
if you want to add Right to Left language (like Arabic) just use `app:sv_textRightToLeft="true"` attribute in **XML**, and `setSpeedometerTextRightToLeft(true)` method in **code**.<br>
look at the text in this image:

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/RightToLeft.png" width="30%" />

# Speed Text Position
unit Text always attached to speed Text, you can change position using `sv_speedTextPosition` Attribute, in your **XML**:
```xml
app:sv_speedTextPosition="TOP_LEFT"
```
in the **Code**:
```java
speedometer.setSpeedTextPosition(Speedometer.Position.CENTER);
```
this image show you where could put **speed-unit Text**:

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/speedTextPosition.png" width="60%" />

# Start and End Degree
> just for Speedometer family.

you can change the default start degree `135` and End Degree `405` easily.<br>

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/StartEndDegree.png" width="60%" />

in **XML** use `app:sv_startDegree` and `app:sv_endDegree` attributes : 
```xml
<com.github.anastr.speedviewlib.SpeedView
        android:id="@+id/speedView"
        android:layout_width="300dp"
        android:layout_height="wrap_content"
        app:sv_startDegree="180"
        app:sv_endDegree="360" />
```

in **code** use `setStartDegree(int)` and `setEndDegree(int)` methods : 
```java
speedView.setStartDegree(180);
speedView.setEndDegree(270);
```

# Control division of the speedometer
> just for Speedometer family.

now you can change the long of lowSpeed and mediumSpeed segments.<br>

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/LowMediumPercent.png" width="60%" />

in **XML** use `sv_lowSpeedPercent` and `sv_mediumSpeedPercent` attributes : 
```xml
<com.github.anastr.speedviewlib.SpeedView
        android:id="@+id/speedView"
        android:layout_width="300dp"
        android:layout_height="wrap_content"
        app:sv_lowSpeedPercent="50"
        app:sv_mediumSpeedPercent="75" />
```

in **code** use `setLowSpeedPercent(int)` and `setMediumSpeedPercent(int)` methods : 
```java
speedView.setLowSpeedPercent(25);
speedView.setMediumSpeedPercent(75);
```

# Speedometer Modes
> just for Speedometer family.

if you want to change indicator's position, or make **semi-circular Gauge** ...., you need to change `sv_speedometerMode`, this image tell you what `sv_speedometerMode` can do:

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/modes.png" />

change `speedometerMode` in **XML**:
```xml
app:sv_speedometerMode="TOP"
```
in the **Code**:
```java
speedometer.setSpeedometerMode(Speedometer.Mode.TOP_LEFT);
```

# Light Effect
since v1.2.0, you can add light effect behind the indicator like this:

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/LightEffect.gif" width="30%" />

if you like to use this effect just use `sv_withIndicatorLight="true"` and you can customize its color `sv_indicatorLightColor="#BB0000FF"` _or in your code by its methods_.

> for **Light Effect Color** add some transparent to make the effect as light (recommend #BB in hex).

# Ticks
just like [AwesomeSpeedometer](https://github.com/anastr/SpeedView/wiki/3.-AwesomeSpeedometer), **since V 1.1.5** you can add labels at each tick points.

<img src="https://github.com/anastr/SpeedView/blob/master/images/usage/ticks.png" width="40%" />

simply, you must specify the number of _ticks_ and the library will calculate its values and positions.

in **XML** use `sv_tickNumber` attribute like this:

```xml
<com.github.anastr.speedviewlib.SpeedView``
        ``android:id="@+id/speedometer"``
        ``android:layout_width="250dp"``
        ``android:layout_height="wrap_content"``
        ``android:layout_gravity="center_horizontal"``
        ``app:sv_tickNumber="6"/>
```

in your **Code**:
```java
speedometer.setTickNumber(10);
```

by defult, [AwesomeSpeedometer](https://github.com/anastr/SpeedView/wiki/3.-AwesomeSpeedometer) has **TickNumber = 9**.

### Custom Tick Label
you can add simple label to each tick in your speedometer, just use `OnPrintTickLabel` interface.
for Example: we want to change tick `1000` to `1 km`.
```java
speedometer.setOnPrintTickLabel(new OnPrintTickLabel() {
    @Override
    public CharSequence getTickLabel(int tickPosition, int tick) {
        if(tick >= 1000)
            return String.format(Locale.getDefault(), "%.1f Km", tick / 1000f);
        return null; //null means draw default tick label.
        // also you can return SpannableString to change color, textSize, lines...
    }
});
```
this will draw `n M` before `1000` value, and `n Km` when `value>=1000`.

### Custom Ticks
you can add custom ticks at custom speed value, like so:
```java
speedometer.setTicks(0, 10, 45, 100, ...);
```
_Be Careful_, custom ticks will be removed if you change [Start and End Degree](#start-and-end-degree).

### tickPadding

if you don't like its position you can change padding value easily using `sv_tickPadding="10dp"`, 
or `speedometer.setTickPadding(15);` in **java code**.
> We recommended to leave it at default value.