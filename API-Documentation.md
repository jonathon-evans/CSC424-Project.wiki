# Linetracker APIs:
NOTE: Unix timestamps need to be in whole seconds (divide Javascript timestamp by 1000).
## Random Valid Timestamp:
### /api/timestamp

Returns:
```JSON
{"fresh":"unix_timestamp","starb":"unix_timestamp"}
```
***
## Image DB Access:
### /api/ImgDB/<FR|SB><unix_timestamp>.jpg

Returns: `image/jpeg`
***
## Random Image:
### /api/<fresh|starb>

Returns: `image/jpeg`
***
## Results DB Access:
### /api/results
#### Valid Querystrings:
##### ?loc=<FR|SB>&time=<unix_timestamp>
Returns: Instantaneous Results
```JSON
[{"time": "unix_timestamp" ,"class":[0-5],"sclass":"class_string"}]
```
##### ?loc=<FR|SB>&time=<unix_timestamp>&span=hourly
Returns: Hourly Average of Results for Past 11 Hours

NOTE: This query will floor the time to the nearest hour.
```JSON
{
"unix_timestamp-10h":[0-5],
"unix_timestamp-9h":[0-5],
"unix_timestamp-8h":[0-5],
"unix_timestamp-7h":[0-5],
"unix_timestamp-6h":[0-5],
"unix_timestamp-5h":[0-5],
"unix_timestamp-4h":[0-5],
"unix_timestamp-3h":[0-5],
"unix_timestamp-2h":[0-5],
"unix_timestamp-1h":[0-5],
"unix_timestamp":[0-5]
}
```
