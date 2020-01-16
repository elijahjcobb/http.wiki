You can easily require that a request follows a specific type. This project uses [typit](https://www.npmjs.com/package/typit) which is written by a close friend of mine. All you need to do is specify a `types` object when creating a new request.

If an incoming request does not provide the required types, an error will be send and then the socket will be closed.

### Example
```typescript
endpointGroup.get("/endpoint", {
	handler: async(req: HRequest, res: HResponse): Promise<void> => {
                const body: {name: string, age: number} = req.getBody();
		res.sendString(`Yay ${body.name}, provided the right types!`);
	},
	types: {
		age: StandardType.NUMBER,
		name: StandardType.STRING
	}
});
```

For more documentation view [typit on NPM](https://www.npmjs.com/package/typit).