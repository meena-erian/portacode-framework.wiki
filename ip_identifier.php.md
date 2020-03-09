# ip_identifier.php

This script makes an IP lookup for the client's IP address  (ie. $_SERVER['REMOTE_ADDR']) getting its geographic information and processes the client's user agent request header (ie. $_SERVER['HTTP_USER_AGENT']) parsing it into an associative array.

## Returning Global Variables

### `array $browser`

An associative array with the following key-value pairs.

 | Key | Value |
 |-----|-------|
 | **platform** | The operating system of the client device (eg. Windows, Android, IOS...) | 
 | **browser** | Chrome, Safari or Opera etc.. |
 | **device_type** | eg. **Desktop**, **Tablet** or **Mobile Phone**... |
 | **device_pointing_method** | eg. **mouse** or **touchscreen**... |
 | **ismobiledevice** | boolean value |
 | **istablet** | boolean value |
 | **crawler** | boolean value |

***



### `array $ipinfo`

An associative array with the following key-value pairs.

 | Key | Value |
 |-----|-------|
 | **hostname** | The hostname of the network device (Usually set by the ISP) |
 | **city** | The city in which the IP address is registered | 
 | **region** | Approximate region of the IP address |
 | **country** | The country from which the IP address was issued | 
 | **loc** | Approximate location ( No likely to be accurate) |
 | **org** | The organization issuing the IP address (usually the ISP) |
 | **postal** | Postal code of for the IP address (Usually blank) |