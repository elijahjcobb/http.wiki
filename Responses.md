An `HResponse` is the primary medium of which a server can reply to a client. In an endpoint handler, you will be provided with a response object that is already initialized. When you use a response, there are many helpful methods provided but you can operate as low-level as sending data at the byte level.
 
### Base
The base two methods that all helper methods utilize are `write(b: Buffer)` and `writeEnd()`. You can call `write` as many times as you wish. Every time you call `write` a buffer will be pushed through the open TCP socket to the client. There is a cache built into this so correct chunk sizes will be used. When you call `writeEnd()` the TCP socket will be closed. You can only call `writeEnd` once you have called `write` at least once. Conversely, you may not call `write` after you have called `writeEnd`.

### Helpers

### Errors
### Status
### Headers