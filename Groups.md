One of the most important features in hydrogen is the ability to attach child endpoint groups. Once you have a endpoint group set up for the server, you attach new endpoint groups at a specific endpoint on the current endpoint group.

### Example
```typescript
const rootEndpointGroup: HEndpointGroup = new HEndpointGroup();
const userEndpointGroup: HEndpointGroup = new HEndpointGroup();

userEndpointGroup.post("/sign-in", async(req: HRequest, res: HResponse) => {
	res.sendString("Yay!");
});

rootEndpointGroup.attach("/user", userEndpointGroup);
new HHTTPServer(rootEndpointGroup).start();
```

### Separate Files
You can easily break up the different endpoint groups into different files and just export the `HEndpointGroup` instance and import it in another endpoint group.
#### `user-endpoint.ts`
```typescript
import {HEndpointGroup, HRequest, HResponse} from "hydrogen";

export const userEndpoint: HEndpointGroup = new HEndpointGroup();

userEndpoint.post("/sign-in", async(req: HRequest, res: HResponse) => {
	res.sendString("Yay!");
});
```

#### `index.ts`
```typescript
import {HEndpointGroup, HHTTPServer,} from "hydrogen";
import {userEndpoint} from "./user-endpoint";

const rootEndpointGroup: HEndpointGroup = new HEndpointGroup();
rootEndpointGroup.attach("/user", userEndpoint);
new HHTTPServer(rootEndpointGroup).start();

```