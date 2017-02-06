# commonteamroster

### Arguments:

  * TeamID
```diff
+ required
```
  * Season (string)
```diff
- required (default = current season)
Supported Format: '2016-17' (^\d{4}-\d{2}$)
```
  * LeagueID (string)
```diff
+ optional
```

### Code Examples:
```php
use Michaskruzelka\NBA\Api;
use Michaskruzelka\NBA\Api\Constants;
$teams = Constants::TEAMS;
$api = Api::instance();

// Atlanta Hawks
$resource = $api->commonTeamRoster($teams['ATL']['id']);
// Atlanta Hawks, 1994-95
$resource = $api->commonTeamRoster($teams['ATL']['id'], '1994-95');

// Working with result set
// Raw data
$raw = $resource->getResultSets();
// Team Roster
$results = $resource->getCommonTeamRoster();
// Paul Millsap
$results = $resource->getCommonTeamRosterByPlayer('Paul Millsap');
// Coaches
$results = $resource->getCoaches();
// Mike Budenholzer
$results = $resource->getCoachesByCoachName('Mike Budenholzer');
// Head Coach
$results = $resource->getHeadCoach();
// Assistant Coaches
$results = $resource->getAssistantCoaches();
// Trainers
$results = $resource->getTrainers();
```

### Result Examples:

Team Roster

```php
array(16) {
  [0]=>
  array(13) {
    ["TeamID"]=>
    int(1610612737)
    ["SEASON"]=>
    string(4) "2016"
    ["LeagueID"]=>
    string(2) "00"
    ["PLAYER"]=>
    string(12) "Paul Millsap"
    ["NUM"]=>
    string(1) "4"
    ["POSITION"]=>
    string(1) "F"
    ["HEIGHT"]=>
    string(3) "6-8"
    ["WEIGHT"]=>
    string(3) "246"
    ["BIRTH_DATE"]=>
    string(12) "FEB 10, 1985"
    ["AGE"]=>
    float(31)
    ["EXP"]=>
    string(2) "10"
    ["SCHOOL"]=>
    string(14) "Louisiana Tech"
    ["PLAYER_ID"]=>
    int(200794)
  }
  [1]=>
  array(13) {
    ...
  }
  ...
}
```

Coaches

```php
array(7) {
  [0]=>
  array(11) {
    ["TEAM_ID"]=>
    int(1610612737)
    ["SEASON"]=>
    string(4) "2016"
    ["COACH_ID"]=>
    string(9) "BUD315126"
    ["FIRST_NAME"]=>
    string(4) "Mike"
    ["LAST_NAME"]=>
    string(11) "Budenholzer"
    ["COACH_NAME"]=>
    string(16) "Mike Budenholzer"
    ["COACH_CODE"]=>
    string(16) "mike_budenholzer"
    ["IS_ASSISTANT"]=>
    float(1)
    ["COACH_TYPE"]=>
    string(10) "Head Coach"
    ["SCHOOL"]=>
    string(16) "College - Pomona"
    ["SORT_SEQUENCE"]=>
    float(4)
  }
  [1]=>
  array(11) {
    ["TEAM_ID"]=>
    int(1610612737)
    ["SEASON"]=>
    string(4) "2016"
    ["COACH_ID"]=>
    string(9) "HAM011489"
    ["FIRST_NAME"]=>
    string(6) "Darvin"
    ["LAST_NAME"]=>
    string(3) "Ham"
    ["COACH_NAME"]=>
    string(10) "Darvin Ham"
    ["COACH_CODE"]=>
    string(10) "darvin_ham"
    ["IS_ASSISTANT"]=>
    float(2)
    ["COACH_TYPE"]=>
    string(15) "Assistant Coach"
    ["SCHOOL"]=>
    string(20) "College - Texas Tech"
    ["SORT_SEQUENCE"]=>
    float(31)
  }
  [2]=>
  array(11) {
    ...
  }
  ...
}
```