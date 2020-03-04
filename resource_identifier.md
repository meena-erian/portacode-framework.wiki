# resource_identifier.php

resource_identifier.php is used to identify the requested resource and map it to it's intended file effectively sending the proper HTTP response in the proper format and with the proper HTTP headers.

## Content

### array $mime_types

**Definition**
```php
$mime_types = array(
    'svg'     => 'image/svg+xml',
    'css'     => 'text/css',
    'js'      => 'application/x-javascript',
    'json'    => 'application/json',
    'htm'     => 'text/html',
    'html'    => 'text/html',
    'xml'     => 'text/xml',
    "txt"     => "text/plain"
);
```


***


### function resolve_request_to
Resolves the client's request to a particular directory according to [Portacode's resource mapping scheme](#portacodes-resource-mapping-scheme)

**Definion**
```php
function resolve_request_to(string $dir)
```

**Parameters**
* `$dir`: Link to the directory to which the request will be mapped almost as if $dir is the server's public directory. However, it will be mapped according to [Portacode's resource mapping scheme](#portacodes-resource-mapping-scheme) which is a little different than that of the Apache server.

**Return value**
This function does not return as the HTTP response is sent withing it and the script is terminated before it returns.


***


## Portacode's resource mapping scheme

Portacode's resource mapping scheme defines the way Portacode serves resources in a `protected public directory`. A `protected public directory` is any directory published using the function `resolve_request_to($dir)`. 

Files and folders in the protected public directory are loaded according to the following rules.

### Rules:

* Any `JavaScript`, `JSON`, `CSS`, `HTML`, `HTM`, `SVG`, `XML`, or `TXT` file in the protected public directory is compressed and served as is with the proper mime type.

* Any `ICO`, `PNG`, `GIF`, `WEBP`, `JPG`, or `JPEG` file is served with the header `Cache-Control: max-age=600` along with the proper `Content-Type` and `Content-Length` headers.

* If an `index.php`, `index.html`, or `index.htm` file was found in a directory, resources linking to that directory will be mapped to that index with php having higher priority.

* If a file with the name `default.php` was found in a directory, all unresolved requests under that directory will be mapped to that file. Example: if you have `/users/default.php`, then requests such as `/users/anything` will be sent to `default.php`

* Files with the name `config.php` are interpreted for all resources lying under the same directory or any child directories before loading the resource itself. This is different that `default.php` as it's like adding a library file; It's interpreted first and the resource routing continues after it unless it terminated the process.

* If there is a php file ending with  `.p.php` such as `filepath/case-sensitive-name.p.php` then requests to `/filepath/case-sensitive-name` will be sent to it hiding the extension.

* `index.php` files cannot be requested directly. ie. if you have `/somedir/index.php` then the URL `/somedir` is sent to `index.php` however, the URL `/somedir/index.php` returns 404.