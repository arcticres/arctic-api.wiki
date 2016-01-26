The system defaults to throwing exceptions on errors. So you can just use a standard `try` statement to catch any errors:

```php
try {
    // try some api function here
} 
catch \Arctic\Exception $e {
    // handle error here
    // errors could be a malformed query during development, incorrect credentials or communications errors
}
```

Alternatively, if you prefer to handle errors another way, it is configurable through the init.i.php file and the following options are supported:

https://github.com/nathanntg/arctic-api/blob/master/includes/Api.php#L19-L22

Assuming that no error is thrown, you will get a list of objects back when running any of those query commands shown in the earlier code Dean passed along.