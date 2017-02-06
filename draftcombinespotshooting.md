# draftcombinespotshooting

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
$resource = $api->draftCombineSpotShooting();
// 2016-17 Season
$resource = $api->draftCombineSpotShooting(null, '2016-17');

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

mkruzelka@hp-envy:nba-stats-api$ php test.php
array(7) {
  [0]=>
  array(51) {
    ["TEMP_PLAYER_ID"]=>
    int(16006)
    ["PLAYER_ID"]=>
    NULL
    ["FIRST_NAME"]=>
    string(5) "Jaron"
    ["LAST_NAME"]=>
    string(11) "Blossomgame"
    ["PLAYER_NAME"]=>
    string(17) "Jaron Blossomgame"
    ["POSITION"]=>
    string(2) "SF"
    ["FIFTEEN_CORNER_LEFT_MADE"]=>
    int(1)
    ["FIFTEEN_CORNER_LEFT_ATTEMPT"]=>
    int(5)
    ["FIFTEEN_CORNER_LEFT_PCT"]=>
    float(0.2)
    ["FIFTEEN_BREAK_LEFT_MADE"]=>
    int(4)
    ["FIFTEEN_BREAK_LEFT_ATTEMPT"]=>
    int(5)
    ["FIFTEEN_BREAK_LEFT_PCT"]=>
    float(0.8)
    ["FIFTEEN_TOP_KEY_MADE"]=>
    int(3)
    ["FIFTEEN_TOP_KEY_ATTEMPT"]=>
    int(5)
    ["FIFTEEN_TOP_KEY_PCT"]=>
    float(0.6)
    ["FIFTEEN_BREAK_RIGHT_MADE"]=>
    int(2)
    ["FIFTEEN_BREAK_RIGHT_ATTEMPT"]=>
    int(5)
    ["FIFTEEN_BREAK_RIGHT_PCT"]=>
    float(0.4)
    ["FIFTEEN_CORNER_RIGHT_MADE"]=>
    int(1)
    ["FIFTEEN_CORNER_RIGHT_ATTEMPT"]=>
    int(5)
    ["FIFTEEN_CORNER_RIGHT_PCT"]=>
    float(0.2)
    ["COLLEGE_CORNER_LEFT_MADE"]=>
    NULL
    ["COLLEGE_CORNER_LEFT_ATTEMPT"]=>
    NULL
    ["COLLEGE_CORNER_LEFT_PCT"]=>
    NULL
    ["COLLEGE_BREAK_LEFT_MADE"]=>
    NULL
    ["COLLEGE_BREAK_LEFT_ATTEMPT"]=>
    NULL
    ["COLLEGE_BREAK_LEFT_PCT"]=>
    NULL
    ["COLLEGE_TOP_KEY_MADE"]=>
    NULL
    ["COLLEGE_TOP_KEY_ATTEMPT"]=>
    NULL
    ["COLLEGE_TOP_KEY_PCT"]=>
    NULL
    ["COLLEGE_BREAK_RIGHT_MADE"]=>
    NULL
    ["COLLEGE_BREAK_RIGHT_ATTEMPT"]=>
    NULL
    ["COLLEGE_BREAK_RIGHT_PCT"]=>
    NULL
    ["COLLEGE_CORNER_RIGHT_MADE"]=>
    NULL
    ["COLLEGE_CORNER_RIGHT_ATTEMPT"]=>
    NULL
    ["COLLEGE_CORNER_RIGHT_PCT"]=>
    NULL
    ["NBA_CORNER_LEFT_MADE"]=>
    int(3)
    ["NBA_CORNER_LEFT_ATTEMPT"]=>
    int(5)
    ["NBA_CORNER_LEFT_PCT"]=>
    float(0.6)
    ["NBA_BREAK_LEFT_MADE"]=>
    int(3)
    ["NBA_BREAK_LEFT_ATTEMPT"]=>
    int(5)
    ["NBA_BREAK_LEFT_PCT"]=>
    float(0.6)
    ["NBA_TOP_KEY_MADE"]=>
    int(3)
    ["NBA_TOP_KEY_ATTEMPT"]=>
    int(5)
    ["NBA_TOP_KEY_PCT"]=>
    float(0.6)
    ["NBA_BREAK_RIGHT_MADE"]=>
    int(3)
    ["NBA_BREAK_RIGHT_ATTEMPT"]=>
    int(5)
    ["NBA_BREAK_RIGHT_PCT"]=>
    float(0.6)
    ["NBA_CORNER_RIGHT_MADE"]=>
    int(3)
    ["NBA_CORNER_RIGHT_ATTEMPT"]=>
    int(5)
    ["NBA_CORNER_RIGHT_PCT"]=>
    float(0.6)
  }
  [1]=>
  array(51) {
    ...
  }
  ...
}
```