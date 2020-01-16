An `HResponse` is the primary medium of which a server can reply to a client. In an endpoint handler, you will be provided with a response object that is already initialized. When you use a response, there are many helpful methods provided but you can operate as low-level as sending data at the byte level.
 
### Base
The base two methods that all helper methods utilize are `write(b: Buffer)` and `writeEnd()`. You can call `write` as many times as you wish. Every time you call `write` a buffer will be pushed through the open TCP socket to the client. There is a cache built into this so correct chunk sizes will be used. When you call `writeEnd()` the TCP socket will be closed. You can only call `writeEnd` once you have called `write` at least once. Conversely, you may not call `write` after you have called `writeEnd`.

### Helpers
#### `sendString(s: string): void`
This method will send a string to the client.

#### `sendFile(path: string, options?: HFileSendOptions): void`
This method will find a file using the absolute file path provided and send the file through the socket. There are options which are explained in [Files](Files).

#### `sendBuffer(s: string): void`
This will take the buffer provided and write it to the socket and then immediately call the `writeEnd` method.

#### `sendStream(stream: FS.ReadStream, options?: HFileSendOptions): void`
This method will take a stream provided and stream it to the client handling buffer chunk sizes and is more efficient for larger files than sending the buffer with `sendBuffer`.

#### `sendError(err: HError): void`
This will send an `HError` instance to the client. For more on errors view the [page on errors](Error).

#### `sendHObject(obj: HObject): void`
This method is helpful as you modularize your code. [`HObject`](HObject) is an interface containing one requirement: `bond(): object`. This is helpful for sending objects to the client but keeping some properties private.

### Status
You can call `setStatusCode(value: number): void` on the response before sending anything through the socket.

### Headers
To set a custom header on a response call `setHeader(key: string, value: string | number): void`.