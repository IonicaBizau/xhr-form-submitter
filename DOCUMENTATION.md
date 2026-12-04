## Documentation

You can see below the API reference of this module.

### `getFormData()` <sup><small><kbd>function</kbd></small></sup>

Creates an object containing the names and the values of the form inputs.

#### Return
- **Object** The form data object (name: value)

### `disableInputs()` <sup><small><kbd>function</kbd></small></sup>

This function disables the inputs. It's cool to be called before submiting the form.

#### Return
- **Object** The XHRFormSubmitter instance

### `enableInputs()` <sup><small><kbd>function</kbd></small></sup>

This function enables the inputs. It's cool to be called after receiving the response from server.

#### Return
- **Object** The XHRFormSubmitter instance

### `submit(submitOps)` <sup><small><kbd>function</kbd></small></sup>

Submit the form using a XMLHttpRequest.

#### Params
- **Object** `submitOps`: The submit options

#### Return
- **Object** The XHRFormSubmitter instance

