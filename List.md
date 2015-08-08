[https://developer.wunderlist.com/documentation/endpoints/list](https://developer.wunderlist.com/documentation/endpoints/list)

Method | Description | Arguments
:------------- | :------------- | :-------------
`getLists` | Show all the lists a user has access to
`getList` | Show a list | `int $listId`
`createList` | Create a new list | `array $attributes = []`
`updateList` | Update a list | `int $listId` `array $attributes = []`
`publishList` | Make a list public | `int $listId` `array $attributes = []`
`deleteList` | Delete a list | `int $listId` `array $attributes = []`


#### Examples

```php
$w->getLists();

$w->getList('1234');

$w->createList([
    'title' => 'Groceries'
]);

$w->updateList(1234, [
    'title' => 'Gym routines'
]);

$w->publishList(1234, [
    'public' => true
]);
$w->publishList(1234, [
    'public' => false
]);

$w->deleteList(1234);
```