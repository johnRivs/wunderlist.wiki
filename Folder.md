[https://developer.wunderlist.com/documentation/endpoints/folder](https://developer.wunderlist.com/documentation/endpoints/folder)

Method | Description | Arguments
:------------- | :------------- | :-------------
`getFolders` | Show all the folders a user has access to
`getFolder` | Show a folder | `int $folderId`
`createFolder` | Create a folder | `array $attributes = []`
`updateFolder` | Update a folder | `int $folderId` `array $attributes = []`
`deleteFolder` | Delete a folder | `int $listId`
`getFolderRevisions` | Show the revision for each folder


#### Examples

```php
$w->getFolders();

$w->getFolder(3);

$w->createFolder([
    'title' => 'School',
    'list_ids' => [1234, 2345]
]);

$w->updateFolder(3, [
    'title' => 'School stuff',
    'list_ids' => [1234, 2345, 3456]
]);

$w->deleteFolder(3);

$w->getFolderRevisions();
```