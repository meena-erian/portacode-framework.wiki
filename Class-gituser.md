# gituser.php

gituser.php contains the definition of the class `gituser`. The class gituser represents an interface for interacting with GitHub's OAuth API, Github's RESTful API and also contains functions for creating and managing login sessions.

## Functions



***



### GET
Makes an HTTP request with the method GET on behalf of the current user.

```php
gituser->GET(string $link)
```

**Parameters**
* `$link`: Link to the `api.github.com` REST API to which the request will be sent.

**Return value**
An associative array of the JSON response of the API or **FALSE** on failure. To access the HTTP response headers of the API refer to the following note.

**Note**
Whenever this function is called, the HTTP response headers sent by GitHub's API are stored as an associative array in `gituser->github_response_header`



***



### POST
Makes an HTTP request with the method POST on behalf of the current user.

```php
gituser->POST(string $link, array $args)
```

**Parameters**
* `$link`: Link to the `api.github.com` REST API to which the request will be sent.
* `$args`: An associative array that will be parsed and sent as the POST request body encoded as mime type multipart/form-data.

**Return value**
An associative array of the JSON response of the API or **FALSE** on failure. To access the HTTP response headers of the API refer to the following note.

**Note**
Whenever this function is called, the HTTP response headers sent by GitHub's API are stored as an associative array in `gituser->github_response_header`


***


### PUT
Makes an HTTP request with the method PUT on behalf of the current user.

```php
gituser->PUT(string $link, array $args)
```

**Parameters**
* `$link`: Link to the `api.github.com` REST API to which the request will be sent.
* `$args`: An associative array that will be parsed and sent as the PUT request body encoded as mime type: application/json.

**Return value**
An associative array of the JSON response of the API or **FALSE** on failure. To access the HTTP response headers of the API refer to the following note.

**Note**
Whenever this function is called, the HTTP response headers sent by GitHub's API are stored as an associative array in `gituser->github_response_header`

### decrypt
### encrypt
### generate_session
### get_current_user
### hasBadge
### has_scope
### initialize_by_github_code
### is
### login
### multipart_formdata_encode
### random_key
### revoke_token
### save_http_response_header
### save_http_response_header
### scope_contains