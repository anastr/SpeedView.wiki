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
All indicators: `NoIndicator, NormalIndicator, NormalSmallIndicator, TriangleIndicator, SpindleIndicator, LineIndicator, HalfLineIndicator, QuarterLineIndicator`.

### in Code
```java
speedometer.setIndicator(Indicator.Indicators.SpindleIndicator);
```

> this page still need screenshots.