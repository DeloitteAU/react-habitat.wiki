# WARNINGS

## RHW01

`WARNING: RHW01 Cannot resolve component ... for element.`

This warning is raised when React Habitat cannot find a registration in your bootstrapper container for the *data-component* attribute; or the *data-component* attribute is an empty string.

Registration's are created by either the `Container.register` or `Container.registerAll` methods.

* Check that the value of `data-component` is not empty for this element.
* Check that the value of `data-component` has a matching registration in your container class.

