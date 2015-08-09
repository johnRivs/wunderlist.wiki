[https://developer.wunderlist.com/documentation/endpoints/task_comment](https://developer.wunderlist.com/documentation/endpoints/task_comment)

Method | Description | Arguments
:------------- | :------------- | :-------------
`getComments` | Show all the comments in a list or task | `string $entity` `array $attributes = []`
`getComment` | Show a comment | `int $commentId`
`createComment` | Create a new comment for a task | `array $attributes = []`

#### Examples

```php
$w->getComments('task', [
    'task_id' => 9876
]);
$w->getComments('list', [
    'list_id' => 1234
]);

$w->getComment(14740041);

$w->createComment([
    'task_id' => 9876,
    'text'    => 'That seems easy to do.'
]);
```