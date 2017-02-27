### Ajax Security/SQL injection

For the database functions the CSRF tokens for security are added automatically for update and delete functions. The node `csurf` middleware is added on installation and used throughout the application.

For the insert functions which are done from forms, a hidden input will have to be added to the form as follows:

```
input(type="hidden" name="_csrf" value=_csrf) (PUG format, html works too)
```

This has to be done as the form serializes data.

For deletes and updates routes the token is automatically fetched from a hidden input field available throughout the app.

When writing custom jQuery AJAX functions that do not use the standard update/delete functions aways add theCSRF tokes in the data section of the AJAX call:

```
data: {
 foo: ..
 ...
_csrf: "!{_csrf}"
}
```