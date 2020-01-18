Any time you are within an `HEndpointHandler` or an `HEndpointPostProcessHandler` and an error is thrown, hydrogen will catch the error for you. If the error is of any type but `HError` it sill print the error and send `500 - Internal Server Error` to the client. However, if the object thrown is an instance of an `HError` there is some extra functionality that exists. You can either throw an instance of a `HError` or use the methods provided on `HResponse`.

### Throwing an `HError`
You can get a new instance of `HError` via the static method `init()`. You can call the `msg()` method to add a custom message. You can call `code()` to specify a custom `HErrorStatusCode` to provide. You can either call `show()` or `hide()`. If you call `show()`, the error and code will be sent to the client, if you don't call `show()` or you call `hide()` the error will be logged and a `500 - Internal Server Error` will be sent to the client.
```typescript
throw HError
    .init()
    .msg("I am a teapot!")
    .code(HErrorStatusCode.ImATeapot)
    .show();
```
### Using `HResponse`
**NOTE:** If you use `err()` or `sendError()` the code will continue to run as you aren't throwing anything or returning. So, if you want execution to stop, say `return` before like the example below.
```typescript
endpointGroup.get("/", async(req: HRequest, res: HResponse) => {

    // 1st way to send error.
    return res.err(HErrorStatusCode.ImATeapot, "I'm a teapot!", true);

    // 2nd way to send error.
    return res.sendError(HError
	.init()
	.msg("I'm a teapot!")
	.code(HErrorStatusCode.ImATeapot)
	.show()
    );

});
```