# draftcombinenonstationaryshooting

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
$resource = $api->draftCombineNonStationaryShooting();
// 2003-04 Season
$resource = $api->draftCombineNonStationaryShooting(null, '2003-04');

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
array(1) {
  [0]=>
  array(30) {
    ["TEMP_PLAYER_ID"]=>
    NULL
    ["PLAYER_ID"]=>
    int(2546)
    ["FIRST_NAME"]=>
    string(7) "Carmelo"
    ["LAST_NAME"]=>
    string(7) "Anthony"
    ["PLAYER_NAME"]=>
    string(15) "Carmelo Anthony"
    ["POSITION"]=>
    string(2) "SF"
    ["OFF_DRIB_FIFTEEN_BREAK_LEFT_MADE"]=>
    NULL
    ["OFF_DRIB_FIFTEEN_BREAK_LEFT_ATTEMPT"]=>
    NULL
    ["OFF_DRIB_FIFTEEN_BREAK_LEFT_PCT"]=>
    NULL
    ["OFF_DRIB_FIFTEEN_TOP_KEY_MADE"]=>
    NULL
    ["OFF_DRIB_FIFTEEN_TOP_KEY_ATTEMPT"]=>
    NULL
    ["OFF_DRIB_FIFTEEN_TOP_KEY_PCT"]=>
    NULL
    ["OFF_DRIB_FIFTEEN_BREAK_RIGHT_MADE"]=>
    NULL
    ["OFF_DRIB_FIFTEEN_BREAK_RIGHT_ATTEMPT"]=>
    NULL
    ["OFF_DRIB_FIFTEEN_BREAK_RIGHT_PCT"]=>
    NULL
    ["OFF_DRIB_COLLEGE_BREAK_LEFT_MADE"]=>
    NULL
    ["OFF_DRIB_COLLEGE_BREAK_LEFT_ATTEMPT"]=>
    NULL
    ["OFF_DRIB_COLLEGE_BREAK_LEFT_PCT"]=>
    NULL
    ["OFF_DRIB_COLLEGE_TOP_KEY_MADE"]=>
    NULL
    ["OFF_DRIB_COLLEGE_TOP_KEY_ATTEMPT"]=>
    NULL
    ["OFF_DRIB_COLLEGE_TOP_KEY_PCT"]=>
    NULL
    ["OFF_DRIB_COLLEGE_BREAK_RIGHT_MADE"]=>
    NULL
    ["OFF_DRIB_COLLEGE_BREAK_RIGHT_ATTEMPT"]=>
    NULL
    ["OFF_DRIB_COLLEGE_BREAK_RIGHT_PCT"]=>
    NULL
    ["ON_MOVE_FIFTEEN_MADE"]=>
    NULL
    ["ON_MOVE_FIFTEEN_ATTEMPT"]=>
    NULL
    ["ON_MOVE_FIFTEEN_PCT"]=>
    NULL
    ["ON_MOVE_COLLEGE_MADE"]=>
    NULL
    ["ON_MOVE_COLLEGE_ATTEMPT"]=>
    NULL
    ["ON_MOVE_COLLEGE_PCT"]=>
    NULL
  }
}
```