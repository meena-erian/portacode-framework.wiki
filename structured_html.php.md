# structured_html.php

A simple lightweight tool that makes managing the structure of the frontend much easier.

## Variables

### `string $html_template`

Path to a document template file, interpreted by the PHP engine.



### `array $html_nodes`

An array of arrays where the key of each entry in `$html_nodes` is a name of a node in the template and the value of each entry is an array of strings, where each string is a path to a php file that will be interpreted in the specified node.




***




## Functions

### html set template

Used to select a template file for the frontend output.

```php
html_set_template(string $file)
```

**Parameters**
* `$file`: Path to a template file.

**Return value**
Returns true on success, false on failure.



### html add

Appends $file to the specified $node.

```php
html_add(string $node, string $file)
```



### html print

Prints a node or the whole document depending on the provided parameters. if no parameters are provided, it prints the whole documents. otherwise, it's used on the theme template to print a particular node.

```php
html_print()
or
html_print(string $node, bool $ignore_errors)
```