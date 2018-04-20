### Outgoing Data
* If a microservice returns a value, Arc will trigger an event containing the data as a `string` using [paperboy](https://www.npmjs.com/package/paperboy-communicator).
```javascript
// Automatically triggered when a microservice returns data or uses process.send(data);
paperboy.trigger(`microservice-title`, data);
```
  * Another microservice can listen for this event and do something with the data. 
```javascript
module.exports = () => {
  // Microservices have an instance of paperboy attached to their process
  process.paperboy.on(`microservice-title`, (data) => {});
}
```
* Arc will also `cache` the result returned when the microservice was called which an be retrieved from within the microservice using `process.cache()`.
```javascript
module.exports = () => {
  process.cache(); // The last value this microservice returned will be the result
}
```

> ### **Whats Next?**
> [How to Create A Microservice](https://github.com/altereagle/arc/wiki/How-To-Create-A-Microservice)