# PostParameter
HTTP POST an object and store the result in a parameter. Uses [templating](Templates.md) to generate the URL and body.

## Parameters
|Parameter|Description|
|---|---|
|`transactionIdName`|The name of the parameter containign the transaction ID|
|`url`|The URL of the object using [templating](Templates.md).|
|`head`|The head of the request using [templating](Templates.md).|
|`body`|The body of the POST request using [templating](Templates.md).|
|`parameterName`|The name of the parameter to store the result in.|
