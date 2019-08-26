Before using this SDK you will need to get an authenticated instance. You will be using user level authentication so what can be done with SDK against an instance will depend on that users role and privileges.

We use an `async` function because we need to `await` the authentication service response. Internally the `login` function will cache the returned the authentication token and use it for subsequent requests. All API requests must be authenticated.
```JavaScript
async function authedSDK() {
  const auth = new SDK.Auth();
  const session = await auth.login(
    process.env.ZESTY_USER_EMAIL,
    process.env.ZESTY_USER_PASSWORD
  );

  return new SDK(process.env.ZESTY_INSTANCE_ZUID, session.token);
}
```