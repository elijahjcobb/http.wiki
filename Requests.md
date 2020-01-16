An `HRequest` is the starting point of an endpoint. It contains all information provided in the request. You can access data, headers, and much more. Like everything in hydrogen, you can access very low level things but also have high level sugar on top.

### Instantiating..?
You should never make a `HRequest`. They will be made for you and provided to you. An endpoint handler will provide you with a new request object already linked up with the response and endpoint.

### Headers
You can access the HTTP headers for a request by calling `getHeaders()` which will return an object following [NodeJS HTTP](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/types/node/http.d.ts) `IncomingHttpHeaders`.

### URL
If you want the entire url call `getUrl()`, if you want just the current relative endpoint call `getEndpoint()`.

### Method
To get the type of [HTTP Method](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods), call `getMethod()` which will return an [`HMethod`](https://github.com/elijahjcobb/hydrogen/blob/master/ts/HMethod.ts) which is defined as an enum with the values `GET`, `POST`, `PUT`, `DELETE`.

### Payload
The payload of an object is just the binary data that was in the body of the request. You can call `getPayload(): Buffer | undefined`.

### Body
If you want the body of the request in a nice way you can call `getBody()`. This method is generic and is intended to be used alongside [type checking provided by hydrogen](Types). The easiest way to use it is make a type and create a new local variable. It is generic and defaults to `object` so it is definetely the easiest way to handle data in the body because it will parse for you. It has the signiture: `getBody<T = object>(): T`.
```typescript
const body: {name: string, age: number} = req.getBody();
```
