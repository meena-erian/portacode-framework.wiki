ip_blocker.php provides an easy to use IP blocking API

## Functions

### block_ip

Used to block a specific IP address for a specific period of time and display a suspension message.

```php
block_ip(array $info)
```

**Parameters**
* `$info`: An associative array containing any of the following optional key => value pairs

 |  Key  |  Value  |  Default  |
 |-------|---------|-----------|
 | **ip** | The IP address that will be blocked | `$_SERVER["REMOTE_ADDR"]` |
 | **time** | The duration in seconds during which the network will be blocked | **86400** (24 hours) |
 | **start** | The UNIX timestamp from which the blocking starts. | `$_SERVER["REQUEST_TIME"]` | 
 | **reason** | A message the will be displayed to any device trying to connect to the website while its network is blocked | **Classified** |

**Return value**
Returns true on success, false on failure.