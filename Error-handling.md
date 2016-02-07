The system defaults to throwing exceptions on errors. So you can just use a standard `try` statement to catch any errors:

```php
try {
    // try some api function here
} 
catch (\Arctic\Exception $e) {
    // handle error here
    // errors could be a malformed query during development, incorrect credentials or communications errors
}
```

All exceptions subclass the primary `\Arctic\Exception` class. This allows broad error handling through catching a single exception type, or catching specific subclasses to handle different types of errors. Most of the subclasses correspond with specific HTTP error codes, as the REST API uses the error code to broadly communicate the type of failure in the case of an error. The current subclasses include:

* `\Arctic\Exception\BadRequest` - Corresponds with HTTP 400 response, indicating that the request or the arguments passed did not correspond with a valid API request.
* `\Arctic\Exception\Unauthorized` - Corresponds with HTTP 401 response, indicating incorrect authentication details or an expired token.
* `\Arctic\Exception\Forbidden` - Corresponds with HTTP 403 response, indicating that the current credentials do not provide access to the API method used.
* `\Arctic\Exception\NotFound` - Corresponds with HTTP 404 response, indicating that the requested object was not found.
* `\Arctic\Exception\Server` - Corresponds with HTTP 500 response, likely indicative of a general server failure or application error.
* `\Arctic\Exception\Connection` - Indicative of a communication failure that prevented completing the request.
* `\Arctic\Exception\Parse` - A response was received from the server, but it could not be parsed. This is likely due to a server failure or application error.

Alternatively, if you prefer to handle errors another way, it is configurable through the init.i.php file and the following options are supported:

https://github.com/nathanntg/arctic-api/blob/master/includes/Api.php#L19-L22