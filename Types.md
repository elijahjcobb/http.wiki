You can easily require that a request follows a specific type. This project uses [typit](https://www.npmjs.com/package/typit) which is written by a close friend of mine. All you need to do is specify a `types` object when creating a new request.

If an incoming request does not provide the required types, an error will be send and then the socket will be closed.

### Example
```typescript

```