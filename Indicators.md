# Work with Indicators
from version `1.1.2` you can change the indicator, or remove it for All Speedometers.

### in XML
add app:indicator="" attribute _(enum value)_ to your speedometer to change the indicator.
like so:
```xml
<com.github.anastr.speedviewlib.SpeedView
        android:layout_width="300dp"
        android:layout_height="wrap_content"
        app:indicator="TriangleIndicator" />
```

### in Code
```java
speedometer.setIndicator(Indicator.Indicators.SpindleIndicator);
```

### All indicators
indicator Name | Screenshot | indicator Name | Screenshot
--- | --- | --- | ---
NoIndicator | | NormalIndicator | <img src="https://github.com/anastr/SpeedView/blob/master/images/usage/indicators/NormalIndicator.png" width="90%" />
TriangleIndicator | <img src="https://github.com/anastr/SpeedView/blob/master/images/usage/indicators/TriangleIndicator.png" width="60%" /> | NormalSmallIndicator | <img src="https://github.com/anastr/SpeedView/blob/master/images/usage/indicators/NormalSmallIndicator.png" width="90%" />
SpindleIndicator | <img src="https://github.com/anastr/SpeedView/blob/master/images/usage/indicators/SpindleIndicator.png" width="60%" /> | LineIndicator | <img src="https://github.com/anastr/SpeedView/blob/master/images/usage/indicators/LineIndicator.png" width="90%" />
HalfLineIndicator | <img src="https://github.com/anastr/SpeedView/blob/master/images/usage/indicators/HalfLineIndicator.png" width="60%" /> | QuarterLineIndicator | <img src="https://github.com/anastr/SpeedView/blob/master/images/usage/indicators/QuarterLineIndicator.png" width="90%" />

look at [Style page](https://github.com/anastr/SpeedView/wiki/Style) to see how you can change the **color** and **width**.
