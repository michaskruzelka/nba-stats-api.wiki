# draftcombinestats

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
$resource = $api->draftCombineStats();
// 2015-16 Season
$resource = $api->draftCombineStats(null, '2015-16');

// Working with result set
// Raw data
$raw = $resource->getResultSets();
// Entire result set, no filters
$results = $resource->getDraftCombineStats();
// Carmelo Anthony
$results = $resource->getDraftCombineStatsByPlayerName('Carmelo Anthony');
// Shooting Guard position
$results = $resource->getDraftCombineStatsByPosition('SG');
// Other positions: PG (Point Guard), SF (Small Forward), PF (Power Forward), C (Center), SF-PF, PF-SF, PG-SG, SG-SF, SG-PG, C-PF, etc...
```

### Result Example
```php
array(10) {
  [0]=>
  array(47) {
    ["SEASON"]=>
    string(4) "2016"
    ["PLAYER_ID"]=>
    NULL
    ["FIRST_NAME"]=>
    string(3) "Ron"
    ["LAST_NAME"]=>
    string(5) "Baker"
    ["PLAYER_NAME"]=>
    string(9) "Ron Baker"
    ["POSITION"]=>
    string(2) "SG"
    ["HEIGHT_WO_SHOES"]=>
    float(75.25)
    ["HEIGHT_WO_SHOES_FT_IN"]=>
    string(9) "6' 3.25''"
    ["HEIGHT_W_SHOES"]=>
    float(76.25)
    ["HEIGHT_W_SHOES_FT_IN"]=>
    string(9) "6' 4.25''"
    ["WEIGHT"]=>
    string(5) "212.4"
    ["WINGSPAN"]=>
    float(81.75)
    ["WINGSPAN_FT_IN"]=>
    string(9) "6' 9.75''"
    ["STANDING_REACH"]=>
    float(97.5)
    ["STANDING_REACH_FT_IN"]=>
    string(8) "8' 1.5''"
    ["BODY_FAT_PCT"]=>
    float(7.85)
    ["HAND_LENGTH"]=>
    float(8.75)
    ["HAND_WIDTH"]=>
    float(9.5)
    ["STANDING_VERTICAL_LEAP"]=>
    float(30)
    ["MAX_VERTICAL_LEAP"]=>
    float(35.5)
    ["LANE_AGILITY_TIME"]=>
    float(10.77)
    ["MODIFIED_LANE_AGILITY_TIME"]=>
    float(2.96)
    ["THREE_QUARTER_SPRINT"]=>
    float(3.45)
    ["BENCH_PRESS"]=>
    NULL
    ["SPOT_FIFTEEN_CORNER_LEFT"]=>
    NULL
    ["SPOT_FIFTEEN_BREAK_LEFT"]=>
    NULL
    ["SPOT_FIFTEEN_TOP_KEY"]=>
    NULL
    ["SPOT_FIFTEEN_BREAK_RIGHT"]=>
    NULL
    ["SPOT_FIFTEEN_CORNER_RIGHT"]=>
    NULL
    ["SPOT_COLLEGE_CORNER_LEFT"]=>
    string(3) "5-5"
    ["SPOT_COLLEGE_BREAK_LEFT"]=>
    string(3) "3-5"
    ["SPOT_COLLEGE_TOP_KEY"]=>
    string(3) "2-5"
    ["SPOT_COLLEGE_BREAK_RIGHT"]=>
    string(3) "4-5"
    ["SPOT_COLLEGE_CORNER_RIGHT"]=>
    string(3) "2-5"
    ["SPOT_NBA_CORNER_LEFT"]=>
    string(3) "5-5"
    ["SPOT_NBA_BREAK_LEFT"]=>
    string(3) "0-5"
    ["SPOT_NBA_TOP_KEY"]=>
    string(3) "2-5"
    ["SPOT_NBA_BREAK_RIGHT"]=>
    string(3) "5-5"
    ["SPOT_NBA_CORNER_RIGHT"]=>
    string(3) "4-5"
    ["OFF_DRIB_FIFTEEN_BREAK_LEFT"]=>
    string(3) "5-6"
    ["OFF_DRIB_FIFTEEN_TOP_KEY"]=>
    string(3) "3-6"
    ["OFF_DRIB_FIFTEEN_BREAK_RIGHT"]=>
    string(3) "5-6"
    ["OFF_DRIB_COLLEGE_BREAK_LEFT"]=>
    NULL
    ["OFF_DRIB_COLLEGE_TOP_KEY"]=>
    NULL
    ["OFF_DRIB_COLLEGE_BREAK_RIGHT"]=>
    NULL
    ["ON_MOVE_FIFTEEN"]=>
    string(5) "25-32"
    ["ON_MOVE_COLLEGE"]=>
    NULL
  }
  [1]=>
  array(47) {
    ...
  }
  ...
```