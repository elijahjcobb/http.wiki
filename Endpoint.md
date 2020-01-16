### About
An `HEndpoint` handles everything for every request. An endpoint answers requests with responses for a specific method on a specific endpoint. It has a handler, optional type, and an optional upload manager.

### Instantiating
Although you can obviously create a new endpoint with the `HEndpoint`'s constructor. I **STRONGLY** advice you just use the methods on an [`HEndpointGroup`](Groups).

The methods available for you to create new endpoints are:
* `get(...)`
* `post(...)`
* `put(...)`
* `delete(...)`

They all follow the signature:
`get(endpoint: string, listener: HEndpointConstructorType | HEndpointHandler): void`

You can either pass in an object or a handler when creating a new endpoint. If you pass in an object it must follow the types defined by `HEndpointConstructorType`. If you only need to specify a handler and don't care about the types or uploads requirements you can just provide a function that follows `HEndpointHandler`.

```typescript
type HEndpointConstructorType = {
	handler: HEndpointHandler;
	types?: ObjectTypeDefinition;
	upload?: HUploadManagerConstructorType;
};

type HEndpointHandler = (req: HRequest, res: HResponse) => Promise<void>;
```

### Basic
You can only use one `send...()` method but the following are all the ways you can provide a response.
```typescript
endpointGroup.get("/endpoint", async(req: HRequest, res: HResponse): Promise<void> => {
res.send({msg: "Hello, world!"});
	res.sendString("Hello, world!");
	res.sendFile("/absolute-path-to-file");
	res.sendBuffer(Buffer.from("Hello, world!", "utf8"));
	res.sendStream(FS.createReadStream("/create-a-read-stream"));
	res.sendError(HError.init().msg("The error message").code(HErrorStatusCode.ImATeapot));
	res.err(HErrorStatusCode.ImATeapot, "The error message");
	res.sendHObject({});
});
```
### Type Checking
If you need to do type checking you are going to have to use an object following `HEndpointConstructorType` when you create an endpoint. Type checking is provided by 
### Uploads
### Requests
### Responses