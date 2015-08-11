[https://developer.wunderlist.com/documentation/endpoints/avatar](https://developer.wunderlist.com/documentation/endpoints/avatar)

Method | Description | Arguments
:------------- | :------------- | :-------------
`getAvatar` | Show the avatar URL of a given user | `array $attributes = []`


#### Examples

```php
$w->getAvatar(); // the current user's avatar

$w->getAvatar([
    'user_id' => 7
]);

$w->getAvatar([
    'user_id' => 7,
    'size' => 128
]);

$w->getAvatar([
    'user_id' => 7,
    'size' => null,
    'fallback' => true
]);
```