# FloInput:create

Create an input dialog.

## Parameters

- `title` (string): The title of the input dialog.
- `inputType` ("text"|"small_text"|"number"): The type of input. Can be "text", "small_text" or "number".
- `inputProperties` ([InputProperties](https://github.com/FRFlo/FloInput/wiki/Interfaces#inputproperties)|nil): The properties of the input.
- `callback` (function|nil): The callback function to call after handling the response. The callback function will receive the input value as the first parameter.

## Returns

- `request` (number): The request number of the input.

# FloInput:hide

Hide the input dialog.

## Parameters

- None

## Returns

- None