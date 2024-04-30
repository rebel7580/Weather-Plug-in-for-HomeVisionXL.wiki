----------------------------
## Revision : 1.64
Date : 2024/4/30 1:43:12

Description :

Changes/New Features
  - Updated OpenWeather API from 2.5 to 3.0. as the 2.5 API is deprecated as of 1 May 2024. This change REQUIRES a new subscription to OpenWeather. See the following link for details:
 https://openweathermap.org/one-call-transfer#how
 The OpenWeather API key remains the same as the one used with API 2.5.
  - Added WeatherSum and FcWeatherSum\*, newly available items from OpenWeather. These "Summary" items have "conversational" descriptions of weather conditions. E.g., "You can expect partly cloudy in the morning, with rain in the afternoon", whereas \*Weather\* might just say "Light Rain".

Bug Fixes:
- Fix TLS bug that caused failures of NWS Forecast connections
- For MQTT and web outputs, only included \*WeatherCond\* and \*WeatherSum\* if Openweather is selected.
----------------------------
## Revision : 1.61

Date : 2022/1/30 18:59:8
Description :
- Add current weather item WeatherCond (replacing PressureRateMb),
- Add forecast items FcWeatherCond<i>m</i>

----------------------------
## Revision : 1.60
Date : 2021/12/10 22:50:44

Description :
- Add OpenWeather daily forecast items:
  FcHumidity<i>m</i>, FcDewpoint<i>m</i>,
  FcWindMPH<i>m</i>, FcWindKPH<i>m</i>, FcWindKTS<i>m</i>,
  FcWind<i>m</i>, FcWindDir<i>m</i>, FcWindDegrees<i>m</i>,
  FcWindGustMPH<i>m</i>, FcWindGustKPH<i>m</i>, FcWindGustKT<i>m</i>,
  FcPressureIn<i>m</i>, FcPressureMb<i>m</i>, FcPressureMm<i>m</i>.
- Add OpenWeather current items:
  WindMPH, WindKPH, WindKTS,
  Wind, WindDir, WindDegrees,
  WindGustMPH, WindGustKPH, WindGustKTS.
----------------------------
## Revision : 1.58
Date : 2021/10/31 19:28:33

Weather Source Changes:
<ul>
Weatherbug/Earth Networks has been removed and has been replaced by OpenWeather.org as an option for "Current" weather and "Forecast" weather.
<br><br>
<li>
OpenWeather.org requires an API Key to access their data. Go to Openweather.org to get a free one and enter it into the "Data Source" Configuration tab.
<li>
The variant of OpenWeather APIs (OneCall) implemented in the plug-in use latitude and longitude to determine location.
<ul>
<li>
"City Codes" are no longer supported.
<li>
Station IDs are supported, IF the stations list has been retrieved AND the desired station has latitude and longitude associated with it (not all do). Retrieved station IDs cover the US and US possessions only. 
<li>
Zipcodes (US) are supported, IF the zipcode's latitude and longitude can be found by look-up at geonames.org.
<li>
The "Latitude/Longitude" and "HV User Location" options work as previously.
</ul>
<li>
New weather items available:
<ul>
<li>
"Feels Like" temperature for both Current and Forecasts, in units determined by "Temp Scale" setting.
The "Feels Like" temperature may differ from "Heat Index" or "Wind Chill" values, which are calculated from temperature, humidity and wind speed by a different formula than what OpenWeather uses for "Feels Like".
<li> Morning, Day, Evening, Night forecasts for Temperature and Feels-Like.
<li>
"Cloud Cover", in percent, for both Current and Forecasts.
<li>
"Cloud Cover" has also been added to the "HV Variables" list to download into HV variables, if desired.
<li>
OpenWeather's numeric weather condition is stored in a new "WeatherId" item for Current weather and in the "short condition" (FcScxx) items for Forecast weather.
<li>
The weather condition text <i>string</i> is stored in the "Weather" item for Current weather and in the "long condition" (FcLcxx) items for Forecast weather.
<li>
UV index for both Current and Forecasts.
<li>
Sunrise and Sunset for both Current and Forecasts.
<li>
Moon rise, Moon set, Moon phase (New, Full, etc.) for Forecasts.
</ul>
<li>
New icons. OpenWeather has a significantly smaller set of icons than Weatherbug offered.
Icons are available in "standard" (50x50), 2X (100x100), or 4X (200x200) sizes.
<li>
Pressure Rate-of-Change is no longer supported. The HV weather variable for it will always be set to "255".
<li>
There are no "day" and "night" forecast periods as in NWS (or the former Weatherbug).
All "night" items are set to the "day" values. For example, for day 2, FcDayn2 is set to FcDay2.
</ul>
Other Changes:
<ul>
<li>
Language selection for weather descriptions has been added.
<li>
Out-of-date web links for NWS, Metar, and Mapping have been updated.
A new was added to "restore Links to defaults" to update any old links inyour configuration file.
<li>
Last Configuration tab used is remembered when the Configuration screen is exited via "OK", and will be the active tab when Configuration is reopened.
"Cancel" does not remember last tab used.
<li>
...And in an effort to bring the plug-in up-to-date tech-wise,
it now interfaces with MQTT!
</ul>
Bug Fixes:
<ul>
<li>
NWS forecasts had a bug that prevented any new forecast data from being retrieved 7 days after the plug-in was enabled
or "OK" was clicked on the Weather Configuration Screen.
This bug is now fixed.
<li>
Occasionally, NWS will send back a current weather response that contains only "Hazard Conditions" information.
This caused parsing errors to occur as no temperature values were found.
While these errors weren't easily noticeable by the user, the plug-in now handles these responses more gracefully.
<li>
Weather items on an HTML web page using websockets didn't update automatically if the new value was "0".
This bug is now fixed.
<li>
The command "WeatherSet both METAR" responded by setting just "Current" weather to METAR. While that's not bad since METAR is only valid for current weather, it now only responds to "WeatherSet current METAR" and ignores "both", "forecast" and the default (current and forecast). 
<li>
Fixed libssl1.0.0 for NUC bug.
<li>
Fixed "70% Chance Frozen Mix" icon typo.
</ul>






