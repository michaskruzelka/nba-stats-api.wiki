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
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610612740)
    ["TEAM_CITY"]=>
    string(25) "New Orleans/Oklahoma City"
    ["TEAM_NAME"]=>
    string(7) "Hornets"
    ["START_YEAR"]=>
    string(4) "2005"
    ["END_YEAR"]=>
    string(4) "2006"
    ["YEARS"]=>
    int(2)
    ["GAMES"]=>
    int(164)
    ["WINS"]=>
    int(77)
    ["LOSSES"]=>
    int(87)
    ["WIN_PCT"]=>
    float(0.469)
    ["PO_APPEARANCES"]=>
    int(0)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [4]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610612760)
    ["TEAM_CITY"]=>
    string(13) "Oklahoma City"
    ["TEAM_NAME"]=>
    string(7) "Thunder"
    ["START_YEAR"]=>
    string(4) "2008"
    ["END_YEAR"]=>
    string(4) "2016"
    ["YEARS"]=>
    int(9)
    ["GAMES"]=>
    int(691)
    ["WINS"]=>
    int(423)
    ["LOSSES"]=>
    int(268)
    ["WIN_PCT"]=>
    float(0.612)
    ["PO_APPEARANCES"]=>
    int(6)
    ["DIV_TITLES"]=>
    int(5)
    ["CONF_TITLES"]=>
    int(1)
    ["LEAGUE_TITLES"]=>
    int(0)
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
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610026)
    ["TEAM_CITY"]=>
    string(9) "Cleveland"
    ["TEAM_NAME"]=>
    string(6) "Rebels"
    ["START_YEAR"]=>
    string(4) "1946"
    ["END_YEAR"]=>
    string(4) "1946"
    ["YEARS"]=>
    int(1)
    ["GAMES"]=>
    int(60)
    ["WINS"]=>
    int(30)
    ["LOSSES"]=>
    int(30)
    ["WIN_PCT"]=>
    float(0.5)
    ["PO_APPEARANCES"]=>
    int(1)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [4]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610027)
    ["TEAM_CITY"]=>
    string(6) "Denver"
    ["TEAM_NAME"]=>
    string(7) "Nuggets"
    ["START_YEAR"]=>
    string(4) "1949"
    ["END_YEAR"]=>
    string(4) "1949"
    ["YEARS"]=>
    int(1)
    ["GAMES"]=>
    int(62)
    ["WINS"]=>
    int(11)
    ["LOSSES"]=>
    int(51)
    ["WIN_PCT"]=>
    float(0.177)
    ["PO_APPEARANCES"]=>
    int(0)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [5]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610028)
    ["TEAM_CITY"]=>
    string(7) "Detroit"
    ["TEAM_NAME"]=>
    string(7) "Falcons"
    ["START_YEAR"]=>
    string(4) "1946"
    ["END_YEAR"]=>
    string(4) "1946"
    ["YEARS"]=>
    int(1)
    ["GAMES"]=>
    int(60)
    ["WINS"]=>
    int(20)
    ["LOSSES"]=>
    int(40)
    ["WIN_PCT"]=>
    float(0.333)
    ["PO_APPEARANCES"]=>
    int(0)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [6]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610029)
    ["TEAM_CITY"]=>
    string(12) "Indianapolis"
    ["TEAM_NAME"]=>
    string(4) "Jets"
    ["START_YEAR"]=>
    string(4) "1948"
    ["END_YEAR"]=>
    string(4) "1948"
    ["YEARS"]=>
    int(1)
    ["GAMES"]=>
    int(60)
    ["WINS"]=>
    int(18)
    ["LOSSES"]=>
    int(42)
    ["WIN_PCT"]=>
    float(0.3)
    ["PO_APPEARANCES"]=>
    int(0)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [7]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610030)
    ["TEAM_CITY"]=>
    string(12) "Indianapolis"
    ["TEAM_NAME"]=>
    string(9) "Olympians"
    ["START_YEAR"]=>
    string(4) "1949"
    ["END_YEAR"]=>
    string(4) "1952"
    ["YEARS"]=>
    int(4)
    ["GAMES"]=>
    int(269)
    ["WINS"]=>
    int(132)
    ["LOSSES"]=>
    int(137)
    ["WIN_PCT"]=>
    float(0.49)
    ["PO_APPEARANCES"]=>
    int(4)
    ["DIV_TITLES"]=>
    int(1)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [8]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610031)
    ["TEAM_CITY"]=>
    string(10) "Pittsburgh"
    ["TEAM_NAME"]=>
    string(7) "Ironmen"
    ["START_YEAR"]=>
    string(4) "1946"
    ["END_YEAR"]=>
    string(4) "1946"
    ["YEARS"]=>
    int(1)
    ["GAMES"]=>
    int(60)
    ["WINS"]=>
    int(15)
    ["LOSSES"]=>
    int(45)
    ["WIN_PCT"]=>
    float(0.25)
    ["PO_APPEARANCES"]=>
    int(0)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [9]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610032)
    ["TEAM_CITY"]=>
    string(10) "Providence"
    ["TEAM_NAME"]=>
    string(12) "Steamrollers"
    ["START_YEAR"]=>
    string(4) "1946"
    ["END_YEAR"]=>
    string(4) "1948"
    ["YEARS"]=>
    int(3)
    ["GAMES"]=>
    int(168)
    ["WINS"]=>
    int(46)
    ["LOSSES"]=>
    int(122)
    ["WIN_PCT"]=>
    float(0.273)
    ["PO_APPEARANCES"]=>
    int(0)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [10]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610033)
    ["TEAM_CITY"]=>
    string(9) "Sheboygan"
    ["TEAM_NAME"]=>
    string(8) "Redskins"
    ["START_YEAR"]=>
    string(4) "1949"
    ["END_YEAR"]=>
    string(4) "1949"
    ["YEARS"]=>
    int(1)
    ["GAMES"]=>
    int(62)
    ["WINS"]=>
    int(22)
    ["LOSSES"]=>
    int(40)
    ["WIN_PCT"]=>
    float(0.354)
    ["PO_APPEARANCES"]=>
    int(1)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [11]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610034)
    ["TEAM_CITY"]=>
    string(9) "St. Louis"
    ["TEAM_NAME"]=>
    string(7) "Bombers"
    ["START_YEAR"]=>
    string(4) "1946"
    ["END_YEAR"]=>
    string(4) "1949"
    ["YEARS"]=>
    int(4)
    ["GAMES"]=>
    int(237)
    ["WINS"]=>
    int(122)
    ["LOSSES"]=>
    int(115)
    ["WIN_PCT"]=>
    float(0.514)
    ["PO_APPEARANCES"]=>
    int(3)
    ["DIV_TITLES"]=>
    int(1)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [12]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610035)
    ["TEAM_CITY"]=>
    string(7) "Toronto"
    ["TEAM_NAME"]=>
    string(7) "Huskies"
    ["START_YEAR"]=>
    string(4) "1946"
    ["END_YEAR"]=>
    string(4) "1946"
    ["YEARS"]=>
    int(1)
    ["GAMES"]=>
    int(60)
    ["WINS"]=>
    int(22)
    ["LOSSES"]=>
    int(38)
    ["WIN_PCT"]=>
    float(0.366)
    ["PO_APPEARANCES"]=>
    int(0)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [13]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610036)
    ["TEAM_CITY"]=>
    string(10) "Washington"
    ["TEAM_NAME"]=>
    string(8) "Capitols"
    ["START_YEAR"]=>
    string(4) "1946"
    ["END_YEAR"]=>
    string(4) "1950"
    ["YEARS"]=>
    int(5)
    ["GAMES"]=>
    int(272)
    ["WINS"]=>
    int(157)
    ["LOSSES"]=>
    int(115)
    ["WIN_PCT"]=>
    float(0.577)
    ["PO_APPEARANCES"]=>
    int(3)
    ["DIV_TITLES"]=>
    int(2)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
  [14]=>
  array(15) {
    ["LEAGUE_ID"]=>
    string(2) "00"
    ["TEAM_ID"]=>
    int(1610610037)
    ["TEAM_CITY"]=>
    string(8) "Waterloo"
    ["TEAM_NAME"]=>
    string(5) "Hawks"
    ["START_YEAR"]=>
    string(4) "1949"
    ["END_YEAR"]=>
    string(4) "1949"
    ["YEARS"]=>
    int(1)
    ["GAMES"]=>
    int(62)
    ["WINS"]=>
    int(19)
    ["LOSSES"]=>
    int(43)
    ["WIN_PCT"]=>
    float(0.306)
    ["PO_APPEARANCES"]=>
    int(0)
    ["DIV_TITLES"]=>
    int(0)
    ["CONF_TITLES"]=>
    int(0)
    ["LEAGUE_TITLES"]=>
    int(0)
  }
}
```