# draftcombinedrillresults

### Arguments:

  * LeagueID (string)
```diff
- required (default = '00')
Values: '00' (NBA), '10' (WNBA), '20' (D-League)
```
  * SeasonYear (string)
```diff
- required (default = current season)
Supported Format: '2016-17' (^\d{4}-\d{2}$)
```

### Code Examples
```php
use Michaskruzelka\NBA\Api;
$api = Api::instance();

// No request arguments (NBA, current season)
$resource = $api->draftCombineDrillResults();
// 2003-04 Season
$resource = $api->draftCombineDrillResults(null, '2003-04');

// Working with result set
// Raw data
$raw = $resource->getResultSets();
// Entire result set, no filters
$results = $resource->getResults();
// Carmelo Anthony
$results = $resource->getResultsByPlayerName('Carmelo Anthony');
// Shooting Guard position
$results = $resource->getResultsByPosition('SG');
// Other positions: PG (Point Guard), SF (Small Forward), PF (Power Forward), C (Center), SF-PF, PF-SF, PG-SG, SG-SF, SG-PG, C-PF, etc...
```

### Result Example
```php
array(5) {
  [0]=>
  array(12) {
    ["TEMP_PLAYER_ID"]=>
    NULL
    ["PLAYER_ID"]=>
    int(2586)
    ["FIRST_NAME"]=>
    string(5) "Keith"
    ["LAST_NAME"]=>
    string(6) "Bogans"
    ["PLAYER_NAME"]=>
    string(12) "Keith Bogans"
    ["POSITION"]=>
    string(2) "SG"
    ["STANDING_VERTICAL_LEAP"]=>
    float(29.5)
    ["MAX_VERTICAL_LEAP"]=>
    float(35)
    ["LANE_AGILITY_TIME"]=>
    float(11.43)
    ["MODIFIED_LANE_AGILITY_TIME"]=>
    NULL
    ["THREE_QUARTER_SPRINT"]=>
    float(3.25)
    ["BENCH_PRESS"]=>
    int(10)
  }
  [1]=>
  array(12) {
    ["TEMP_PLAYER_ID"]=>
    NULL
    ["PLAYER_ID"]=>
    int(12076)
    ["FIRST_NAME"]=>
    string(5) "Ruben"
    ["LAST_NAME"]=>
    string(7) "Douglas"
    ["PLAYER_NAME"]=>
    string(13) "Ruben Douglas"
    ["POSITION"]=>
    string(2) "SG"
    ["STANDING_VERTICAL_LEAP"]=>
    float(28.5)
    ["MAX_VERTICAL_LEAP"]=>
    float(35)
    ["LANE_AGILITY_TIME"]=>
    float(11.95)
    ["MODIFIED_LANE_AGILITY_TIME"]=>
    NULL
    ["THREE_QUARTER_SPRINT"]=>
    float(3.27)
    ["BENCH_PRESS"]=>
    int(9)
  }
  [2]=>
  array(12) {
    ...
  }
  ...
}
```