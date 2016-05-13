There are 3 main uses for Feedback:

1. Creating messages
2. Retrieving messages
3. Checking if messages exist

#1. Creating messages#
Creating a message is as simple as:

```php
Feedback::error('Your profile could not be saved.');// or
Feedback::success('The file was uploaded!');// or
Feedback::foo('Bar');
```
To create a message of any type (ex: "error", "success", "foo"), simply call that method.  Feedback's `__callStatic()` magic method then creates your message of that type.

##1.1 Namespacing messages##
You may want to namespace messages so you can display them in different places, or do different things with them. To namespace a message, pass the namespace as the first argument, and your message as the second.  For example:
```php
Feedback::error('technical','Database could not be contacted due to error #5733');
Feedback::error('user','Whoops, we had some technical problems');
```
In the example above, you could possibly send the "technical" error to the system administrator, and display the "user" error to the user.

#2. Retrieving messages#
Messages of any type can be retrieved by prepending `get` to the type.  For example:

```php
Feedback::getError();
Feedback::getSuccess();
Feedback::getFoo();
```

##2.1 Retrieving namespaced messages##
Namespaced messages can be retrieved by passing the namespace string as the first parameter:

```php
Feedback::getError('user');
```
Conversely, if you want to retrieve all messages that are **not** in a given namespace, preface the namespace with "!":

```php
Feedback::getError('!user');
'''