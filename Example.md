## Basic Examples
### Simple Server Sending a String
```typescript
const rootEndpointGroup: HEndpointGroup = new HEndpointGroup();

rootEndpointGroup.get("/hello-world", async(req: HRequest, res: HResponse): Promise<void> => {
	res.sendString("Hello, world!");
});

rootEndpointGroup.get("/hello-obj", async(req: HRequest, res: HResponse): Promise<void> => {
	res.send({x: 1, y: "Hello", z: true});
});

const server: HHTTPServer = new HHTTPServer(rootEndpointGroup);
server.start();
```