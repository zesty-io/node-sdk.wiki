Welcome to the node-sdk wiki!

# Getting Started
This is a basic example of how to setup an authenticated SDK instance and request data.

```JavaScript
// example/basic/index.js

const SDK = require("@zesty-io/sdk");

// !!! Do not commit your password to a repository. This needs to stay secret.
// We only have you enter it here for simplicity of the example.
// Add your user email, password and instance ZUID
const ZESTY_USER_EMAIL = "";
const ZESTY_USER_PASSWORD = "";
const ZESTY_INSTANCE_ZUID = "";

async function main() {
  // Get authenticated session
  const auth = new SDK.Auth();
  const session = await auth.login(ZESTY_USER_EMAIL, ZESTY_USER_PASSWORD);

  // Instantiate sdk instance with instance ZUID and authenticated session token
  const sdk = new SDK(ZESTY_INSTANCE_ZUID, session.token);

  // Request instance data
  const res = await sdk.instance.getModels();

  // View our response data in the console
  console.log(res.data);
}

// Run the function
main();
```


## Further explantions of the example code

1. [Instantiation an authenticated instance](https://github.com/zesty-io/node-sdk/wiki/Instantiation)
2. [Request instance data]()


## Respones & Errors

### Response Object Format

Responses from the API will generally be delivered as objects having the following form:

```javascript
{
  _meta: {
    timestamp: '2019-02-14T18:42:19.279094718Z',
    totalResults: 1,
    start: 0,
    offset: 0,
    limit: 1
  },
  data: // Object or array of objects.
}
```

The content of `data` will be either an object (for endpoints that return one item) or an array containing zero or more objects (endpoints that can return multiple items will return an array regardless of how many items match the query).

### Error Response Format

Responses for error cases will generally be delivered as objects having the following form:

```javascript
{
  reason: 'Textual description',
  statusCode: 401, // HTTP response code from API, 400, 401, 500 etc
  error: 'Something is wrong' // null or string or object with error detail
}
```