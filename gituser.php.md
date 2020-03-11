# gituser.php

gituser.php contains the definition of the class **gituser**. The class gituser represents an interface for interacting with GitHub's OAuth API, Github's RESTful API and also contains functions for creating and managing login sessions.

## Variable 

The following public variables are declared in the class **gituser**

### User variables

<details><summary></summary>

 | Variable | Description |  
 |----------|-------------| 
 | id       | User id in Portacode's database |
 | gitid    | User id in Github's database |
 | handle   | User's Github username (unique but changeable) |
 | name     | User's Name name on Github (not unique and can be blank) |
 | email    | User verified email address |
 | picture  | Link to the user's profile picture on Github |
 | access_token | The toke issued by Github |
 | start    | Unix timestamp of registration on portacode.com |
 | gitstart | Unix timestamp of registration on github.com |
 | scope    | The authorized scope |
 | badge    | Defines additional user permissions |

</details>

### Session variables

<details><summary></summary>

 | Variable | Description |  
 |----------|-------------| 
 | session_ip | The IP address from which the session was registered |
 | session_id | The database id of the session record |
 | session_device | The value of `$_SERVER["USER_AGENT"]` of the device that requested the session |
 | session_country | The country from which the session was created according the IP address creating the session |
 | session_start | The UNIX timestamp of the time when the session was created |
 | session_end | The UNIX timestamp of the expiration date of the session |

</details>

### Temporary variables

<details><summary></summary>

 | Variable | Description |  
 |----------|-------------| 
 | error_log | Used by some functions in the class to log some details on failure |
 | first_login | Indicates whether this is the first time has registred on Portacode or it's just a login |
 | github_response | Used for debugging, contains the response to an API call to Github's RESTful API |
 | github_response_header | Contains the HTTP response headers of the last API call performed by a function within the class |

</details>

## Functions


### GET
<details><summary>
Makes an HTTP request with the method GET on behalf of the current user.</summary>

```php
gituser->GET(string $link)
```

**Parameters**
* `$link`: Link to the `api.github.com` REST API to which the request will be sent.

**Return value**
An associative array of the JSON response of the API or **FALSE** on failure. To access the HTTP response headers of the API refer to the following note.

**Note**
Whenever this function is called, the HTTP response headers sent by GitHub's API are stored as an associative array in `gituser->github_response_header`

</details>


***



### POST
<details><summary>
Makes an HTTP request with the method POST on behalf of the current user.</summary>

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

</details>


***


### PUT
<details><summary>
Makes an HTTP request with the method PUT on behalf of the current user.</summary>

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

</details>


### decrypt
### encrypt
### generate_session
<details><summary>
This function is used to create a new login session, register it on the database, and send its cookie to the client in the response header.</summary>

```php
gituser->generate_session($expires = 480)(string $code)
```

**Parameters**
* `$expires`: The session timeout in minutes.

**Return value**
No return value.

</details>


***


### get_current_user
<details><summary>
This function checks the **PORTACODESESSIONID** cookie to resume an active login session. it's a wrapper for the function gituser::select().</summary>

```php
gituser::get_current_user()
```

**Parameters**
* No parameters

**Return value**
This function returns true a gituser object of the loggedin user on success, **NULL** otherwise if no session cookie was found, or **string** error code returned by gituser::select()

</details>


***


### hasBadge
<details><summary>
Used to check if the user making the HTTP request occupies a specific `$role` in the website. This is a static function, however, it checks the $currentUser global variable as the user in context.</summary>

```php
gituser::hasBadge(string $role)
```

**Parameters**
* `$role`: A predefined role that will be checked.

**Return value**
Returns true is the $currentUser has the badge specified in $role or false otherwise.

</details>


***


### has_scope
<details><summary>
This function is just a wrapper for gituser::scope_contains. It checks if the user in context authorized portacode with the specified $scope. </summary>

```php
gituser->has_scope(string $scope)
```

**Parameters**
* `$scope`: A github authorization scope that will be compared with the currently authorized scopes of the user in context.

**Return value**
Returns true if enough permissions were granted for the specified scope or false otherwise.

</details>


***


### initialize_by_github_code
<details><summary>
This function takes a verification code sent from GitHub's OAuth API and uses is used on login, signup and even for further scope authorization.</summary>

```php
gituser->initialize_by_github_code(string $code)
```

**Parameters**
* `$code`: The 20 bytes hexadecimal string sent by Github to authorize a user to login/signup or to authorize Portacode for further permissions. This function is called on a new and empty **gituser** object in order to initialize it with the proper attributes of that user.

**Return value**
This function returns true on success, otherwise, it returns a string containing one of the following error codes:

| Return Value |  Description |
|--------------|--------------|
| EMAIL_REQUIRED | This only happens if a new user is trying to signup without providing a verified email. |
| BAD_VERIFICATION_CODE | This means that the GitHub API responded by **bad_verification_code** where any of the following conditions can be the reason:<ol><li>The verification code is expired (it has a lifetime of 10 minutes)</li><li>This verification code has already been used in a previous request ( it can be redeemed only once by GitHub)</li><li>Some hacker is trying to access someone's account by brute-force generating a verification code ( That hacker has no chance )</li></ol> |
| USER_REGISTRATION_FAILED | This means that the verification code sent is valid and belongs to a user who's not yet saved on portacode's database. Yet, the backend server failed to register it into the database. This error should never happen. if it ever happened, use `gituser->error_log` to get a more detailed error log. |
| USELESS_REAUTHORIZATION | This means that an already-loggedin user is sending a verification code that doesn't even include any additional permissions. |

To get more detailed information on what caused the error, use `gituser->error_log`.

**Note**
Whenever this function is called, the HTTP response headers sent by GitHub's API are stored as an associative array in `gituser->github_response_header`

</details>


***



### is
<details><summary>
Used to check if the user in context occupies a specific `$role` in the website. Same as gituser::hasBadge except that this function is a memeber function and uses the object context rather than the $currentUser global variable</summary>

```php
gituser->is(string $role)
```

**Parameters**
* `$role`:  A predefined role that will be checked.

**Return value**
Returns true if the user in context has the badge specified in $role or false otherwise.

</details>


***


### login
<details><summary>
This function is used for login, signup, or further authentication by sending the user to github to request a verification code which is then handles by gituser->initialize_by_github_code().</summary>

```php
gituser::login(array $options)
```

**Parameters**
* `$options`: An array containing any of the following options.

 | Option | Description | Default |
 |--------|-------------|---------|
 | scope | The authorization scope to be requested | `user:email` |
 | stay_loggedin | **DEPRECATED** | **true** | 
 | redirect_uri | **RESERVED** | `https://portacode.com/authorized` |
 | redirect_to | The resource to which the client will be redirected upon successful authorization | `$_SERVER['SCRIPT_URI']` |
 | state | **RESERVED** | **RESERVED** |
 | return | When set to true, the function returns the generated link to Github's OAuth login. This approrach is not recommended | **false** |

**Return value**
This function has no return value unless $options["return"] is set to **true**; in such case the function returns the generated link to Github's OAuth login rather than redirecting the user to it.

</details>


***


### scope_contains
<details><summary>A comparision function for authorization scopes.</summary>

```php
gituser::scope_contains(string $large, string $small)
```

**Parameters**
* `$large`: An authorization scope or comma-separated scopes.
* `$small`: An authorization scope or comma-separated scopes.

**Return value**
Returns true if the $large scope contains or implies all scopes in the $small scope or more. False otherwise.

</details>


***


### multipart_formdata_encode
### random_key
### revoke_token
### save_http_response_header