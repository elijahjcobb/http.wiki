Creating an actual server to host a hydrogen application is **VERY** easy. There are two different server types you can use. `HHTTPServer` and if you want HTTPS use `HHTTPSServer`.

To create a new server instance, pass in a [`HEndpointGroup`](Groups). The endpoint group you provide will act as the root endpoint group for the entire application. You can still attach children to the root endpoint group with the `attach(endpoint: string, endpointGroup: HEndpointGroup) => void` method on `HEndpointGroup`.

### Creating an `HHTTPServer`
```typescript
const endpointGroup: HEndpointGroup = ...
const server: HHTTPServer = new HHTTPServer(endpointGroup);
server.start();
```

### Creating an `HHTTPSServer`
Just like an `HHTTPServer`, first pass in the endpoint group you would like to use as the root endpoint group. Then pass in a buffer for a key, and then a buffer for a certificate.
```typescript
const server: HHTTPSServer = new HHTTPSServer(endpointGroup, Buffer.from(""), Buffer.from(""));
server.start();
```
I recommend using [certbot](https://certbot.eff.org/) with [letsencrypt](https://letsencrypt.org/) to get free signed HTTPS certificates. It is very easy to use.

### Listener
Both the start method on `HHTTPServer` and `HHTTPSServer` follow `start(port: number, listener?: () => void): void`. You can provide an anonymous function as the listener parameter. Once the server starts, the listener will be fired.