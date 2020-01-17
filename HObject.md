There is an interface you can implement that will require one method. The method is `bond() => object`. By making your classes implement `HObject`, you can send an instance of your class while filtering out properties that should not be sent to the client. This will obviously not be used every time but it is helpful to be able to send the most common properties to the client.

If you call `sendHObject(obj: HObject) => void` on a `HResponse` instance and when you do, the `HResponse` will call `bond()` on your instance and then send the object returned from `bond()` to your client.

```typescript
import {HObject, HEndpointGroup, HRequest, HResponse} from "./index";

class MyUserClass implements HObject {
	
	public name: string | undefined;
	public id: string | undefined;
	public password: string | undefined;
	
	public bond(): object {
		return {name: this.name, id: this.id};
	}
	
}

const endpointGroup: HEndpointGroup = new HEndpointGroup();

endpointGroup.get("/user", async(req: HRequest, res: HResponse) => {
	
	const u: MyUserClass = new MyUserClass();
	u.name = "Elijah";
	u.id = "abc";
	u.password = "do-not-share-also-dont-store-plain-text-ya-goon";
	
	res.sendHObject(u);
	
});
```