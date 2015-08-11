[https://developer.wunderlist.com/documentation/endpoints/authorization](https://developer.wunderlist.com/documentation/endpoints/authorization)

Method | Description | Arguments
:------------- | :------------- | :-------------
`authUrl` | The URL where the user will be redirected to in order to authorize your app | `string $state` `string $callbackUrl`
`getAuthToken` | Get the user's access token | `string $code`

**Note: I strongly suggest to read [this](https://github.com/johnRivs/wunderlist#authorization) in order to perform authorization. Examples can be found there.**