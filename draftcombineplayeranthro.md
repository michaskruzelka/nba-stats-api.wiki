# draftcombineplayeranthro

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
$resource = $api->draftCombinePlayerAnthro();
// 2003-04 Season
$resource = $api->draftCombinePlayerAnthro(null, '2003-04');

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
mkruzelka@hp-envy:nba-stats-api$ php test.php
array(1) {
  [0]=>
  array(18) {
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
    ["HEIGHT_WO_SHOES"]=>
    float(78.25)
    ["HEIGHT_WO_SHOES_FT_IN"]=>
    string(9) "6' 6.25''"
    ["HEIGHT_W_SHOES"]=>
    NULL
    ["HEIGHT_W_SHOES_FT_IN"]=>
    NULL
    ["WEIGHT"]=>
    string(3) "233"
    ["WINGSPAN"]=>
    float(84)
    ["WINGSPAN_FT_IN"]=>
    string(6) "7' 0''"
    ["STANDING_REACH"]=>
    float(105.5)
    ["STANDING_REACH_FT_IN"]=>
    string(8) "8' 9.5''"
    ["BODY_FAT_PCT"]=>
    float(8)
    ["HAND_LENGTH"]=>
    NULL
    ["HAND_WIDTH"]=>
    NULL
  }
}
```