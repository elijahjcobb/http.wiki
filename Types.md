You can easily require that a request follows a specific type. This project uses
[@element-ts/oxygen](https://github.com/element-ts/oxygen) which is another package in the
[element-ts](https://element-ts.com) family. All you need to do is specify a `types` object when creating a new
endpoint. If an incoming request does not provide the required types, an error will be sent and then the socket will be
closed.

### Example
```typescript
endpointGroup.get("/endpoint", {
	handler: async(req: HRequest, res: HResponse): Promise<void> => {
                const body: {name: string, age: number} = req.getBody();
		res.sendString(`Yay ${body.name}, provided the right types!`);
	},
	types: {
		age: OStandardType.number,
		name: OStandardType.string
	}
});
```

For more documentation view [oxygen on Github](https://github.com/element-ts/oxygen).