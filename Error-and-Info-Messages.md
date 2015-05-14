Error messages are used to warn the user when something went wrong.  Info messages are used to inform the user when something has changed or was updated.

Aauth supports both built-in error and info messages, and user-defined errors.

>For example, if you are trying to send a private message to yourself, you will get an error. 
>Another example: if you try to create a group that already exists, you will get a "Group Exists" error.

Note: However, errors are not fatal and do not stop execution of the code.

Aauth system error messages can be customized in the Aauth Language file.

The most useful case is logging in and registering. If user has entered wrong information -- such as a password that is too short, an invalid email, or an invalid character -- you will get an array of any, and all, errors.

##Lifespan##
Error and info messages are temporary and last only for the duration of the current request.  Optionally, messages can be added as flash data (see Codeigniter session documentation) which will make them available only on the next server request.

## Error Messages ##

**$this->aauth->error()**
Adds an error message to the error message stack
```php
$this->aauth->error('Please fill in all required fields on the form');
// Adds a single error message to the stack
```
Optionally you can set a flag to make the error message available only on the next request.
```php
$this->aauth->error('You have been logged out due to inactivity', TRUE);
// Adds a single error message to the flash data error stack available on the next request.
// this is useful if using http redirects in your code
```

**$this->aauth->keep_errors()**
Keeps the flashdata errors for one more page refresh.  Optionally adds the default errors into the
flashdata list.  This should be called last in your controller; and with care, as it could continue
to revive all errors and not let them expire as intended.

This is beneficial when using Ajax Requests.
```php
$this->aauth->keep_errors();
// resets the current flashdata errors
```
If you pass a boolean value of TRUE into the function it will also change all current errors to flashdata errors.
```php
$this->aauth->keep_errors(TRUE);
// resets the current flashdata errors, and moves all current "standard" errors into flashdata errors.
```

**$this->aauth->get_errors_array()**
Returns all errors as an array of strings.
```php
$this->aauth->get_errors_array();
```

**$this->aauth->print_errors()**
Prints error messages to string separated with a customizable divider. Default divider = `<br />`.

```php
$this->aauth->print_errors(' -|- ');
// Produces the error string with the divider of " -|- " instead of the default
```

**$this->aauth->clear_errors()**
Removes all errors from error message stack and clears all associated flashdata error messages
```php
$this->aauth->clear_errors();
// eliminates all current error message
```

## Info Messages ##

Info messages are identical to error message, the difference lies in how they are used.  Info message are intended for trivial warnings and notices.
> For example: when a new user is successfully created, an info message is triggered notifying the user of that fact.

**$this->aauth->info()**
Adds an info message to the info message stack
```php
$this->aauth->info('The form has successfully been submitted');
// Adds a single info message to the stack
```
Optionally you can set a flag to make the info message available only on the next request.
```php
$this->aauth->info('Your account has successfully been created, and you are now logged in.', TRUE);
// Adds a single info message to the flashdata info stack available on the next request.
// this is useful if using http redirects in your code
```

**$this->aauth->keep_infos()**
Keeps the flashdata info messages for one more page refresh.  Optionally adds the default info messages into the
flashdata list.  This should be called last in your controller; and with care, as it could continue
to revive all info messages and not let them expire as intended.

This is beneficial when using Ajax Requests.
```php
$this->aauth->keep_infos();
// resets the current flashdata info messages
```
If you pass a boolean value of TRUE into the function it will also change all current info messages to flashdata info messages.
```php
$this->aauth->keep_infos(TRUE);
// resets the current flashdata info messages, and moves all current "standard" info messages into flashdata errors.
```

**$this->aauth->get_infos_array()**
Returns all info messages as an array of strings.
```php
$this->aauth->get_infos_array();
```

**$this->aauth->print_infos()**

Prints info messages to string separated with a customizable divider. Default divider = `<br />`.

```php
$this->aauth->print_infos(' -|- ');
// Prints the info message string with the divider of " -|- " instead of the default
```

**$this->aauth->clear_infos()**

Removes all info messages from info message stack and clears all associated flashdata info messages
```php
$this->aauth->clear_infoss();
// eliminates all current info message
```

## Method Reference ##
> Coming Soon