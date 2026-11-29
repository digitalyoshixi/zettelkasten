---
tags:
  - web
  - security
  - php
---
A [[Templating Language]] for [[PHP]]
```
{{ var }}
```
# Using as Data
```php
$output = $twig->render("Dear {first_name},", array("first_name" => $user.first_name)
```
# Rendering
```php
$output = $twig->render("Dear " . $_GET['name']);
```