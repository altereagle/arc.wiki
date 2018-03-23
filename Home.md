# Arc Wiki

### Microservices are Modules
### Additional Process Global Methods
### Incoming Arguments

### Microservice Data
* If the module happens to return a value Arc will trigger an event containing the data as a `string` using [paperboy](https://www.npmjs.com/package/paperboy-communicator)
  * Another microservice can listen for this event and do something with the data.
* Arc will also `cache` the result returned when the microservice was called which an be retrieved from within the microservice using `process.cache()`.