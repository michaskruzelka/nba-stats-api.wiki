# franchisehistory

### Arguments:

  * LeagueID (string)
```diff
- required (default = '00')
Values: '00' (NBA), '01' (ABA)
```

### Code Examples
```php
use Michaskruzelka\NBA\Api;
use Michaskruzelka\NBA\Api\Constants;
$api = Api::instance();

// No request arguments (NBA franchise history)
$resource = $api->franchiseHistory();
// ABA franchise history
$leagues = Constants::LEAGUES;
$resource = $api->franchiseHistory($leagues['ABA']);

// Working with result set
// Raw data
$raw = $resource->getResultSets();
// Entire Franchise History, no filters
$fh = $resource->getFranchiseHistory();
// Boston Celtics Franchise History
$teams = Constants::TEAMS;
$bostonId = $teams['BOS']['id'];
$bostonFh = $resource->getFranchiseHistoryByTeamId($miamiId);
// or
$bostonFh = $resource->getFranchiseHistoryByTeamCity('Boston');
// or
$city = $teams['BOS']['city'];
$bostonFh = $resource->getFranchiseHistoryByTeamCity($city);
// or
$bostonFh = $resource->getFranchiseHistoryByTeamName('Celtics');
// or
$teamName = $teams['BOS']['name'];
$bostonFh = $resource->getFranchiseHistoryByTeamName($teamName);
// Franchise History starting 1990
$fhFrom1990 = $resource->getFranchiseHistoryStarting('1990');

// Defunct Teams
$defunctTeams = $resource->getDefunctTeams();
```

### Result Examples

Franchise History
```php
array(5) {
  [0]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610612751)
    ["TEAM_CITY"]=>
    string(8) "Brooklyn"
    ["TEAM_NAME"]=>
    string(4) "Nets"
    ["START_YEAR"]=>
    string(4) "2012"
    ["END_YEAR"]=>
    string(4) "2016"
    ["YEARS"]=>
    int(5)
    ["GAMES"]=>
    int(378)
    ["WINS"]=>
    int(161)
    ["LOSSES"]=>
    int(217)
    ["WIN_PCT"]=>
    float(0.425)
    ["PO_APPEARANCES"]=>
    int(3)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [1]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610612746)
    ["TEAM_CITY"]=>
    string(2) "LA"
    ["TEAM_NAME"]=>
    string(8) "Clippers"
    ["START_YEAR"]=>
    string(4) "2015"
    ["END_YEAR"]=>
    string(4) "2016"
    ["YEARS"]=>
    int(2)
    ["GAMES"]=>
    int(132)
    ["WINS"]=>
    int(84)
    ["LOSSES"]=>
    int(48)
    ["WIN_PCT"]=>
    float(0.636)
    ["PO_APPEARANCES"]=>
    int(1)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [2]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610612740)
    ["TEAM_CITY"]=>
    string(11) "New Orleans"
    ["TEAM_NAME"]=>
    string(8) "Pelicans"
    ["START_YEAR"]=>
    string(4) "2013"
    ["END_YEAR"]=>
    string(4) "2016"
    ["YEARS"]=>
    int(4)
    ["GAMES"]=>
    int(297)
    ["WINS"]=>
    int(128)
    ["LOSSES"]=>
    int(169)
    ["WIN_PCT"]=>
    float(0.43)
    ["PO_APPEARANCES"]=>
    int(1)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [3]=>
  array(15) {
    ...
  }
  [4]=>
  array(15) {
    ...
  }
}
```

Defunct Teams
```php
array(15) {
  [0]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610023)
    ["TEAM_CITY"]=>
    string(8) "Anderson"
    ["TEAM_NAME"]=>
    string(7) "Packers"
    ["START_YEAR"]=>
    string(4) "1949"
    ["END_YEAR"]=>
    string(4) "1949"
    ["YEARS"]=>
    int(1)
    ["GAMES"]=>
    int(64)
    ["WINS"]=>
    int(37)
    ["LOSSES"]=>
    int(27)
    ["WIN_PCT"]=>
    float(0.578)
    ["PO_APPEARANCES"]=>
    int(1)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [1]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610024)
    ["TEAM_CITY"]=>
    string(9) "Baltimore"
    ["TEAM_NAME"]=>
    string(7) "Bullets"
    ["START_YEAR"]=>
    string(4) "1947"
    ["END_YEAR"]=>
    string(4) "1953"
    ["YEARS"]=>
    int(7)
    ["GAMES"]=>
    int(450)
    ["WINS"]=>
    int(158)
    ["LOSSES"]=>
    int(292)
    ["WIN_PCT"]=>
    float(0.351)
    ["PO_APPEARANCES"]=>
    int(3)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(1)
  }
  [2]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610025)
    ["TEAM_CITY"]=>
    string(7) "Chicago"
    ["TEAM_NAME"]=>
    string(5) "Stags"
    ["START_YEAR"]=>
    string(4) "1946"
    ["END_YEAR"]=>
    string(4) "1949"
    ["YEARS"]=>
    int(4)
    ["GAMES"]=>
    int(240)
    ["WINS"]=>
    int(147)
    ["LOSSES"]=>
    int(93)
    ["WIN_PCT"]=>
    float(0.612)
    ["PO_APPEARANCES"]=>
    int(4)
    ["DIV_TITLES"]=>
    int(1)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [3]=>
  array(15) {
    ...
  }
  ...
}
```