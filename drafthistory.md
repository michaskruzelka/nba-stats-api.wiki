# drafthistory

### Arguments:

  * LeagueID (string)
```diff
- required (default = '00')
Values: '00' (NBA), '01' (ABA)
```
  * Season (string | integer)
```diff
+ optional
Supported format: '2003' (^\d{4}$)
```
  * TeamID (string | integer)
```diff
+ optional
```
  * RoundNum (string | integer)
```diff
+ optional
Values: 1, 2
```
  * RoundPick (string | integer)
```diff
+ optional
Values: 1, 2, ..., 30
```
  * OverallPick (string | integer)
```diff
+ optional
Values: 1, 2, ..., 60
```
  * TopX (string)
```diff
+ optional
```
  * College (string)
```diff
+ optional
```

### Code examples
```php
use Michaskruzelka\NBA\Api;
use Michaskruzelka\NBA\Api\Constants;
$api = Api::instance();

// No request arguments (NBA draft history)
$resource = $api->draftHistory();
// ABA draft history
$resource = $api->draftHistory('01');
// or
$leagues = Constants::LEAGUES;
$resource = $api->draftHistory($leagues['ABA']);
// 2003 Draft, 2nd round
$resource = $api->draftHistory(null, 2003, null, 2);
// Miami Heat Draft History
$teams = Constants::TEAMS;
$miamiId = $teams['MIA']['id'];
$resource = $api->draftHistory(null, null, $miamiId);

// Working with result set
// Raw data
$raw = $resource->getResultSets();
// Entire result set, no filters
$draft = $resource->getDraftHistory();
// LeBron James
$jamesDraft = $resource->getDraftHistoryByPersonId(2544);
// or
$jamesDraft = $resource->getDraftHistoryByPlayerName('LeBron James');
// 2003 Draft
$draft2003 = $resource->getDraftHistoryBySeason('2003');
// 1st Round Draft
$firstRoundDraft = $resource->getDraftHistoryByRoundNumber(1);
// 2nd pick, both rounds
$secondPick = $resource->getDraftHistoryByRoundPick(2);
// 2nd pick, 1st round
$secondOverallPick = $resource->getDraftHistoryByOverallPick(2);
// Last pick
$lastPick = $resource->getDraftHistoryByOverallPick(60);
// Miami Heat Draft History
$teams = Constants::TEAMS;
$miamiId = $teams['MIA']['id'];
$miamiDraft = $resource->getDraftHistoryByTeamId($miamiId);
// or
$miamiDraft = $resource->getDraftHistoryByTeamCity('Miami');
// or
$city = $teams['MIA']['city'];
$miamiDraft = $resource->getDraftHistoryByTeamCity($city);
// or
$miamiDraft = $resource->getDraftHistoryByTeamName('Heat');
// or
$teamName = $teams['MIA']['name'];
$miamiDraft = $resource->getDraftHistoryByTeamName($teamName);
// or
$miamiDraft = $resource->getDraftHistoryByTeamAbbreviation('MIA');
// Draft from Syracuse University
$draftFromSyracuse = $resource->getDraftHistoryByOrganization('Syracuse');
// Draft from all colleges/universities
$draftFromColleges = $resource->getDraftHistoryFromCollege();
// Draft from other teams
$draftFromTeams = $resource->getDraftHistoryFromOtherTeam();
// Draft from high schools
$draftFromSchools = $resource->getDraftHistoryFromHighSchool();
```

### Result Example
```php
array(2) {
  [0]=>
  array(12) {
    ["PERSON_ID"]=>
    int(2544)
    ["PLAYER_NAME"]=>
    string(12) "LeBron James"
    ["SEASON"]=>
    string(4) "2003"
    ["ROUND_NUMBER"]=>
    int(1)
    ["ROUND_PICK"]=>
    int(1)
    ["OVERALL_PICK"]=>
    int(1)
    ["TEAM_ID"]=>
    int(1610612739)
    ["TEAM_CITY"]=>
    string(9) "Cleveland"
    ["TEAM_NAME"]=>
    string(9) "Cavaliers"
    ["TEAM_ABBREVIATION"]=>
    string(3) "CLE"
    ["ORGANIZATION"]=>
    string(24) "Saint Vincent-Saint Mary"
    ["ORGANIZATION_TYPE"]=>
    string(11) "High School"
  }
  [1]=>
  array(12) {
    ["PERSON_ID"]=>
    int(2573)
    ["PLAYER_NAME"]=>
    string(12) "Maciej Lampe"
    ["SEASON"]=>
    string(4) "2003"
    ["ROUND_NUMBER"]=>
    int(2)
    ["ROUND_PICK"]=>
    int(1)
    ["OVERALL_PICK"]=>
    int(30)
    ["TEAM_ID"]=>
    int(1610612752)
    ["TEAM_CITY"]=>
    string(8) "New York"
    ["TEAM_NAME"]=>
    string(6) "Knicks"
    ["TEAM_ABBREVIATION"]=>
    string(3) "NYK"
    ["ORGANIZATION"]=>
    string(12) "Madrid (ESP)"
    ["ORGANIZATION_TYPE"]=>
    string(18) "College/University"
  }
}
```