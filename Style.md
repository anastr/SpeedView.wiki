this is general options to styling basic options.
Here are some attributes "in `XML`" to style gauges and speedometers _(All of these have setting methods in code)_:

## for All Gauges
* `sv_speedTextFormat` to make Current speed shown as _INTEGER or FLOAT_.
* `sv_tickTextFormat` to make ticks shown as _INTEGER or FLOAT_.
* `sv_unit` to change unit Text.
* `sv_unitUnderSpeedText` to make **unit Text** under **speed Text**.
  * true : <img src="https://github.com/anastr/SpeedView/blob/master/images/usage/unitUnderSpeedText.png" />
  * false : <img src="https://github.com/anastr/SpeedView/blob/master/images/usage/unitSideSpeedText.png" />
* `sv_unitSpeedInterval` space between **unit Text** and **speed Text**.
* `sv_speedTextTypeface` change **speed-unit Text's** font, (_put font's file path in assets_).
* `sv_textTypeface` change **Text's** font, (_put font's file path in assets_).
* `sv_speedTextColor` the color of **speed text**.
* `sv_unitTextColor` the color of **unit text**.
* `sv_textColor` the color of other text in speedometer.
* `sv_speedTextSize`  the size of **speed text**.
* `sv_unitTextSize`  the size of **unit text**.
* `sv_textSize` the size of other text in speedometer.
* `sv_lowSpeedPercent`&`sv_mediumSpeedPercent` the end of [low and medium sections](https://github.com/anastr/SpeedView/wiki/Usage#control-division-of-the-speedometer).
* `sv_textRightToLeft` flip speed and unit text.
* `sv_speedTextPosition` Change position of **speed-unit Text**, [see how it work](https://github.com/anastr/SpeedView/wiki/Usage#speed-text-position).
* `sv_speedTextPadding` Speed-Unit Text padding.

## for Speedometers family
* `sv_backgroundCircleColor` exactly like `backgroundColor`, but in circle shape.
* `sv_indicatorColor` the color of the [indicator](https://github.com/anastr/SpeedView/wiki/Indicators).
* `sv_centerCircleColor` the color of the center circle _"doesn't allow to All Speedometer"_.
* `sv_markColor` the color of the **marks** _"doesn't allow to All Speedometer"_.
* `sv_lowSpeedColor` the color of [low section](https://github.com/anastr/SpeedView/wiki/Usage#control-division-of-the-speedometer).
* `sv_mediumSpeedColor` the color of [medium section](https://github.com/anastr/SpeedView/wiki/Usage#control-division-of-the-speedometer).
* `sv_highSpeedColor` the color of [high section](https://github.com/anastr/SpeedView/wiki/Usage#control-division-of-the-speedometer).
* `sv_speedometerColor` some speedometer doesn't have (low, medium, high) colors, so it just have `speedometerColor`.
* `sv_speedometerWidth` the width of all [(low, medium, high) sections](https://github.com/anastr/SpeedView/wiki/Usage#control-division-of-the-speedometer).
* `sv_startDegree`&`sv_endDegree` the start of sections, look at [Start and End Degree](https://github.com/anastr/SpeedView/wiki/Usage#start-and-end-degree).
* `sv_indicator` to change [indicator shape](https://github.com/anastr/SpeedView/wiki/Indicators).
* `sv_indicatorWidth` the width of [indicator](https://github.com/anastr/SpeedView/wiki/Indicators).
* `sv_withIndicatorLight` to add [Light Effect](https://github.com/anastr/SpeedView/wiki/Usage#light-effect) to the indicator.
* `sv_indicatorLightColor` to change lightEffect's color.
* `sv_speedometerMode` Change the overall shape, [see how it work](https://github.com/anastr/SpeedView/wiki/Usage#speedometer-modes).
* `sv_cutPadding` fix indicator cutting when change speedometerMod.
* `sv_tickNumber` add **[Ticks](https://github.com/anastr/SpeedView/wiki/Usage#ticks)**.
  * `sv_tickPadding` add padding for Ticks.

