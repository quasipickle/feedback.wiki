Messages of any type can be retrieved by prepending `get` to the type.  For example:

```php
Feedback::getError();
Feedback::getSuccess();
Feedback::getFoo();
```

To retrieve all messages regardless of type, simply call
```php
Feedback::get();
```

## Retrieving namespaced messages ##  
Namespaced messages can be retrieved by passing the namespace string as the first parameter:

```php
Feedback::getError('user');
```
Conversely, if you want to retrieve all messages of a type that are **not** in a given namespace, preface the namespace with "!":

```php
Feedback::getError('!user');
Feedback::getError('!*'); // This will return all error messages without ANY namespace
```

To retrieve all messages in a namespace, regardless of type, simply call 
```php
Feedback::get('.yournamespace');
```

### Further examples ###
Let's say you've created the following messages:

```php
Feedback::error('Basic error');
Feedback::error('user','User error');
Feedback::success('Basic success');
Feedback::success('user','User success');
```
Then,
```php
Feedback::getError()
```
Would return the messages "_Basic error_","_User error_"

```php
Feedback::getError('user')
```
Would return the message "_User error_"

```php
Feedback::get('.user');
```
Would return the messages "_User error_","_User success_".  **Note the selector starts with a period** - which indicates a namespace.  If that period wasn't there, this method call would return all messages of type 'user' (there are none in this example)

```php
Feedback::get('error!*');
```
Would return the message "_Basic error_"