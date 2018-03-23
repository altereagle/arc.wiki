# Arc Wiki

### Microservices are Modules
* A microservice can be thought of as a module that is responsible for one kind of thing.
* In the context of Arc, a module is a [Node module](https://nodejs.org/api/modules.html) with a function set to the **exports** property.
```javascript
module.exports = () => {
  return `This module says hi!`;
};
```

### Additional Process Global Methods
* Arc *extends* the default process global for modules.
* These additional methods are available within Arc microservices.

| method | description |
| --- | --- |
| `process.send()` | *Send data to Arc to be triggered as an event* |
| `process.cache("cache-this", "value")` | *Save some string value to the cache* |
| `process.cache("cache-this")` |  *Retrieve some cached string value* |

```javascript
module.exports = () => {
  process.send(`hello!`);
  process.cache(`cache-this`, `value`);
  process.cache(`cache-this`);
};
```

### Incoming Arguments
* Microsevice modules are always sent some additional information
```javascript
module.exports = ({settings = {}, incoming = {}}) => {
  const {protocol, path, data} = incoming;
};
```

| argument | description |
| --- | --- |
| settings | The settings that were set in the config for this microservice. |
| incoming | An object containing incoming information for this microservice. |
| incoming.protocol | The protocol that was set in the config for this microservice. |
| incoming.path | The protocol path that was used when calling this microservice. |
| incoming.data | Any data that was sent when calling this microservice. |

### Microservice Data
* If the module happens to return a value Arc will trigger an event containing the data as a `string` using [paperboy](https://www.npmjs.com/package/paperboy-communicator)
  * Another microservice can listen for this event and do something with the data.
* Arc will also `cache` the result returned when the microservice was called which an be retrieved from within the microservice using `process.cache()`.