# How portacode.com works

The Apache server at portacode.com is configured to route ALL requests to index.php regardless of what hostname/domain-name is being requested, what resource type (image/css/js/etc..) or what resource string or query string or whatever parameters in the HTTP request. 

That provides a fixed starting point for all requests, just like a `main()` function in C/C++.

The centralized starting point of execution provides the following features:

* It provides a layer of security, where this one and only one gate to the server can be guarded by security scripts. Any PHP file included at the beginning of index.php (such as IP_Blocker) will take effect on all resources even image files. The fact that no other files are stored in the public directory guarantees that any HTTP request will only be served through this PHP script.
* It provides an additional level of moderation beyond that of the Apache server since all the traffic can be logged and monitored by a custom PHP script.
* It makes reading, studying, and debugging the code much easier as the fixed starting point allows you to easily trace the code and figure out where the PHP engine would go for each request.
* It provides an easier way to manage, categorize, and route all requests.


# Contents

* :file_folder: src
  * :file_folder: github
  * :file_folder: lib
  * :file_folder: protected
  * :earth_africa: public
    * :page_facing_up: [.htaccess](https://github.com/meena-erian/portacode-framework/blob/master/src/public/.htaccess)
    * :page_facing_up: index.php
  * :page_facing_up: github.php
  * :page_facing_up: debug.php
  * :page_facing_up: portacode.php
