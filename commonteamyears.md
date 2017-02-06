# commonteamyears

### Arguments:

  * LeagueID (string)
```diff
- required (default = '00')
Values: '00' (NBA), '01' (ABA), '10' (WNBA), '20' (D-League)
```

### Code Examples
```php
use Michaskruzelka\NBA\Api;
use Michaskruzelka\NBA\Api\Constants;
$api = Api::instance();
$teams = Constants::TEAMS;
$leagues = Constants::LEAGUES;

// No requrest arguments (NBA)
$resource = $api->commonTeamYears();
// ABA
$resource = $api->commonTeamYears($leagues['ABA']);
// WNBA
$resource = $api->commonTeamYears($leagues['WNBA']);
// D-League
$resource = $api->commonTeamYears($leagues['D']);

// Working with result set
// Raw data
$raw = $resource->getResultSets();
// Entire result set, no filters
$results = $resource->getTeamYears();
// Memphis Grizzlies
$results = $resource->getTeamYearsByTeamId($teams['MEM']['id']);
// or
$results = $resource->getTeamYearsByAbbreviation('MEM');
// Since 1995
$results = $resource->getTeamYearsSince('1995');
```

### Result Example
```php
array(3) {
  [0]=>
  array(5) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610612740)
    ["MIN_YEAR"]=>
    string(4) "2002"
    ["MAX_YEAR"]=>
    string(4) "2016"
    ["ABBREVIATION"]=>
    string(3) "NOP"
  }
  [1]=>
  array(5) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610612761)
    ["MIN_YEAR"]=>
    string(4) "1995"
    ["MAX_YEAR"]=>
    string(4) "2016"
    ["ABBREVIATION"]=>
    string(3) "TOR"
  }
  [2]=>
  array(5) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610612763)
    ["MIN_YEAR"]=>
    string(4) "1995"
    ["MAX_YEAR"]=>
    string(4) "2016"
    ["ABBREVIATION"]=>
    string(3) "MEM"
  }
}
```