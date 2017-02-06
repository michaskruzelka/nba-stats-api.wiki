# commonallplayers

### Arguments

  * LeagueID (string)
```diff
- required (default = '00')
Values: '00' (NBA), '01' (ABA), '10' (WNBA), '20' (D-League)
```
  * Season (string)
```diff
- required (default = current season)
Supported Format: '2016-17' (^\d{4}-\d{2}$)
```
  * IsOnlyCurrentSeason (int)
```diff
- required (default = 1)
Values: 1 (current season), 0 (all seasons)
```

### Code Examples
```php
use Michaskruzelka\NBA\Api;
use Michaskruzelka\NBA\Api\Constants;
$leagues = Constants::LEAGUES;
$teams = Constants::TEAMS;
$api = Api::instance();

// No request arguments (NBA, current season)
$resource = $api->commonAllPlayers();
// 2003-04 Season
$resource = $api->commonAllPlayers(null, '2003-04');
// All Seasons
$resource = $api->commonAllPlayers(null, null, 0);
// D-League
$resource = $api->commonAllPlayers($leagues['D']);

// Working with result set
// Raw data
$raw = $resource->getResultSets();
// Entire result set, no filters
$results = $resource->getCommonAllPlayers();
// Steven Adams
$results = $resource->getCommonAllPlayersByPersonId(203500);
// or
$results = $resource->getCommonAllPlayersByDisplayFirstLast('Steven Adams');
// Oklahoma City Thunder
$results = $resource->getCommonAllPlayersByTeamId($teams['OKC']['id']);
// or
$results = $resource->getCommonAllPlayersByTeamCity($teams['OKC']['city']);
// or
$results = $resource->getCommonAllPlayersByTeamName($teams['OKC']['name']);
// or
$results = $resource->getCommonAllPlayersByTeamCode($teams['OKC']['code']);
// or
$results = $resource->getCommonAllPlayersByTeamAbbreviation('OKC');
// Since 2000
$results = $resource->getCommonAllPlayersSince('2000');
// Until 2000
$results = $resource->getCommonAllPlayersUntil('2000');
```

### Result Example
```php
array(15) {
  [0]=>
  array(13) {
    ["PERSON_ID"]=>
    int(203518)
    ["DISPLAY_LAST_COMMA_FIRST"]=>
    string(13) "Abrines, Alex"
    ["DISPLAY_FIRST_LAST"]=>
    string(12) "Alex Abrines"
    ["ROSTERSTATUS"]=>
    int(1)
    ["FROM_YEAR"]=>
    string(4) "2016"
    ["TO_YEAR"]=>
    string(4) "2016"
    ["PLAYERCODE"]=>
    string(12) "alex_abrines"
    ["TEAM_ID"]=>
    int(1610612760)
    ["TEAM_CITY"]=>
    string(13) "Oklahoma City"
    ["TEAM_NAME"]=>
    string(7) "Thunder"
    ["TEAM_ABBREVIATION"]=>
    string(3) "OKC"
    ["TEAM_CODE"]=>
    string(7) "thunder"
    ["GAMES_PLAYED_FLAG"]=>
    string(1) "Y"
  }
  [1]=>
  array(13) {
    ...
  }
  [2]=>
  ...
}
```