# commonplayerinfo

### Arguments:

  * PlayerID (int)
```diff
- required
```

### Code Examples:

```php
use Michaskruzelka\NBA\Api;
$api = Api::instance();

// Steven Adams
$resource = $api->commonPlayerInfo(203500);

// Working with result set
// Raw data
$raw = $resource->getResultSets();
// Common info
$results = $resource->getCommonPlayerInfo();
// Headline stats
$results = $resource->getPlayerHeadlineStats();
```

### Result Examples:

Common Info

```php
array(1) {
  [0]=>
  array(29) {
    ["PERSON_ID"]=>
    int(203500)
    ["FIRST_NAME"]=>
    string(6) "Steven"
    ["LAST_NAME"]=>
    string(5) "Adams"
    ["DISPLAY_FIRST_LAST"]=>
    string(12) "Steven Adams"
    ["DISPLAY_LAST_COMMA_FIRST"]=>
    string(13) "Adams, Steven"
    ["DISPLAY_FI_LAST"]=>
    string(8) "S. Adams"
    ["BIRTHDATE"]=>
    string(19) "1993-07-20T00:00:00"
    ["SCHOOL"]=>
    string(10) "Pittsburgh"
    ["COUNTRY"]=>
    string(11) "New Zealand"
    ["LAST_AFFILIATION"]=>
    string(22) "Pittsburgh/New Zealand"
    ["HEIGHT"]=>
    string(3) "7-0"
    ["WEIGHT"]=>
    string(3) "255"
    ["SEASON_EXP"]=>
    int(3)
    ["JERSEY"]=>
    string(2) "12"
    ["POSITION"]=>
    string(6) "Center"
    ["ROSTERSTATUS"]=>
    string(6) "Active"
    ["TEAM_ID"]=>
    int(1610612760)
    ["TEAM_NAME"]=>
    string(7) "Thunder"
    ["TEAM_ABBREVIATION"]=>
    string(3) "OKC"
    ["TEAM_CODE"]=>
    string(7) "thunder"
    ["TEAM_CITY"]=>
    string(13) "Oklahoma City"
    ["PLAYERCODE"]=>
    string(12) "steven_adams"
    ["FROM_YEAR"]=>
    int(2013)
    ["TO_YEAR"]=>
    int(2016)
    ["DLEAGUE_FLAG"]=>
    string(1) "N"
    ["GAMES_PLAYED_FLAG"]=>
    string(1) "Y"
    ["DRAFT_YEAR"]=>
    string(4) "2013"
    ["DRAFT_ROUND"]=>
    string(1) "1"
    ["DRAFT_NUMBER"]=>
    string(2) "12"
  }
}
```

Headline Stats

```php
array(1) {
  [0]=>
  array(7) {
    ["PLAYER_ID"]=>
    int(203500)
    ["PLAYER_NAME"]=>
    string(12) "Steven Adams"
    ["TimeFrame"]=>
    string(7) "2016-17"
    ["PTS"]=>
    float(12.1)
    ["AST"]=>
    float(1.1)
    ["REB"]=>
    float(7.9)
    ["PIE"]=>
    float(0.109)
  }
}
```