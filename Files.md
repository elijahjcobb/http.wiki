hydrogen has built in support for both downloading and uploading files. You can use a stream or memory for both transfers with methods available on `HRequest` objects and `HResponse` objects.

## Uploading
Supporting file uploading is very easy with hydrogren. When registering an `HEndpoint` to an `HEndpointGroup` use an object instead of just a handler. Supply the `upload` key with its corresponding object that follows the `HUploadManagerConstructorType` type.
```typescript
type HUploadManagerConstructorType = {
	location: HUploadManagerLocation.PAYLOAD | HUploadManagerLocation.STREAM;
	extensions?: string[];
	sizeLimit?: number;
};
```

#### Location
For location specify a enum value from `HUploadManagerLocation` as either `PAYLOAD` or `STREAM`.
#### Extensions
If you choose to provide `extensions` the file uploaded must follow an extension you provide.
#### Size Limit
The size limit will limit the amount of bytes allowed. If it is passed, an error will be sent and the TCP socket will be closed.
### Payload
If you choose `PAYLOAD` as the type of upload, the data will be found on the `HRequest` instance by calling `getPayload() => Buffer | undefined`.
### Stream
If you choose `STREAM` as the type of upload, the data will be streamed to a file in the file system at `/tmp/X` where `X` is a random hex encoded string of 8 bytes. On the `HRequest` you can call `getPayloadStreamPath() => string | undefined` to get the path of the file, you can call `getPayloadStream() => FS.ReadStream | undefined` to get a filesystem read-only stream, or you can call `getPayloadStreamData() => Buffer | undefined` to get a buffer of the data.
### Example
```typescript
endpointGroup.post("/profile-picture", {
	handler: async(req: HRequest, res: HResponse): Promise<void> => {

		const stream: FS.ReadStream | undefined = req.getPayloadStream();
		if (stream == undefined) return res.err(HErrorStatusCode.BadRequest, "You did not give an upload.");
		
		// do stuff with the stream
		
	},
	upload: {
		location: HUploadManagerLocation.STREAM,
		sizeLimit: 5_000_000,
		extensions: ["jpeg", "jpg", "png"]
	}
});
```

## Downloading
Sending files is just as easy and a very similar process. You can either stream data to the client or send it all once as a buffer. Either way you send the file you have access to specify an options object. The object needs to follow the interface `HFileSendOptions`.

```typescript
interface HFileSendOptions {
	type?: HFileSendType.PREVIEW || HFileSendType.DOWNLOAD;
	name?: string;
	mime?: { type: string, subtype: string };
	length?: number;
}
```

Whichever method you choose you must specify an absolute path.

### Payload
```typescript
endpointGroup.get("/profile-picture", async(req: HRequest, res: HResponse): Promise<void> => {
	res.sendFile("/absolute/path/to/file");
});
```
### Stream
```typescript
endpointGroup.get("/profile-picture", async(req: HRequest, res: HResponse): Promise<void> => {
	res.sendStream(FS.createReadStream("/absolute/path/to/file"));
});
```