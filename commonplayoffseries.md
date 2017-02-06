# commonplayoffseries

### Arguments:

  * LeagueID (string)
```diff
- required (default = '00')
Values: '00' (NBA), '20' (D-League)
```
  * Season (string)
```diff
- required (default = current season)
Supported Format: '2016-17' (^\d{4}-\d{2}$)
```
  * SeriesID (string)
```diff
+ optional
```

### Code Examples:
```php
use Michaskruzelka\NBA\Api;
use Michaskruzelka\NBA\Api\Constants;
$leagues = Constants::LEAGUES;
$teams = Constants::TEAMS;
$api = Api::instance();

// No request arguments (NBA, current season)
$resource = $api->commonPlayoffSeries();
// Playoff 2016
$resource = $api->commonPlayoffSeries(null, '2015-16');
// D-League
$resource = $api->commonPlayoffSeries($leagues['D']);

// Working with result set
// Raw data
$raw = $resource->getResultSets();
// Entire result set, no filters
$results = $resource->getPlayoffSeries();
// Games at Oklahoma City
$results = $resource->getPlayoffSeriesByHomeTeamId($teams['OKC']['id']);
// Oklahoma City: guest games
$results = $resource->getPlayoffSeriesByVisitorTeamId($teams['OKC']['id']);
```

### Result Example

```php
array(18) {
  [0]=>
  array(5) {
    ["GAME_ID"]=>
    string(10) "2041500101"
    ["HOME_TEAM_ID"]=>
    int(1612709919)
    ["VISITOR_TEAM_ID"]=>
    int(1612709904)
    ["SERIES_ID"]=>
    string(9) "204150010"
    ["GAME_NUM"]=>
    int(1)
  }
  [1]=>
  array(5) {
    ...
  }
  ...
}
```