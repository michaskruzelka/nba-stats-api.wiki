# drafthistory

### Arguments:

  * LeagueID (string)
```diff
- required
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

