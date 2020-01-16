An `HRequest` is the starting point of an endpoint. It contains all information provided in the request. You can access data, headers, and much more. Like everything in hydrogen, you can access very low level things but also have high level sugar on top.

### Headers
You can access the HTTP headers for a request by calling `getHeaders()` which will return an object following [NodeJS HTTP](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/types/node/http.d.ts) `IncomingHttpHeaders`.
### URL
### Method
### Payload
### Body