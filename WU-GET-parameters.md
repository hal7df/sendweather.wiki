# Required
  * `ID`: Station ID
  * `PASSWORD`: Password
  * `dateutc`: Percent-encoded date string
    * `YYYY-MM-DD HH:MM:SS`
    * `YYYY-MM-DD+HH%3AMM%3ASS`
  * `action`: requested action to take
    * `updateraw`: update weather station data

# Weather fields
  * `tempf`: Temperature in Fahrenheit
  * `dewptf`: Dew point in Fahrenheit
  * `humidity`: Relative humidity (in %)
  * `baromin`: Barometric pressure in inHg
  * `winddir`: Wind direction in degrees
  * `windspeedmph`: Wind speed in mph
  * `windgustmph`: Wind gust in mph
  * `rainin`: Hourly rain rate in inches

# Miscellaneous
  * `softwaretype`: Software identification string