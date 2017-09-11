# Work with Indicators
since version `1.1.2` you can change the indicator, or remove it for All Speedometers.
> just for Speedometer family.

### in XML
add `app:sv_indicator=""` attribute _(enum value)_ to your speedometer to change the indicator.
like so:
```xml
<com.github.anastr.speedviewlib.SpeedView
        android:layout_width="300dp"
        android:layout_height="wrap_content"
        app:sv_indicator="TriangleIndicator" />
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
KiteIndicator | <img src="https://github.com/anastr/SpeedView/blob/master/images/usage/indicators/KiteIndicator.png" width="60%" /> | NeedleIndicator | <img src="https://github.com/anastr/SpeedView/blob/master/images/usage/indicators/NeedleIndicator.png" width="90%" />

## ImageIndicator
you can add custom indicator, just add indicator's image to your drawable folder, and use **ImageIndicator** Object.<br>
must set the center of indicator in the center of image, and the indicator towards the top,just like this one:

![image indicator](https://github.com/anastr/SpeedView/blob/master/app/src/main/res/drawable/image_indicator1.png)

to create object you cans use: `new ImageIndicator(Context context, int resource)` eysly, but we Recommend to use `new ImageIndicator(Context context, int resource, int width, int height)` to add custom width and height for indicator.
```java
ImageIndicator imageIndicator = new ImageIndicator(getApplicationContext(), R.drawable.image_indicator1);

speedometer.setIndicator(imageIndicator);
```

look at [Style page](https://github.com/anastr/SpeedView/wiki/Style) to see how you can change the **color** and **width**.