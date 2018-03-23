### Additional Process Global Methods
> /microservice/example/index.js
```javascript
module.exports = () => {
  process.send(`hello!`);
  process.cache(`cache-this`, `value`);
  process.cache(`cache-this`);
};
```

* Arc adds methods to the default process global.
* These additional methods are available only within Arc microservices.

| method | description |
| --- | --- |
| process.send() | This method will send data to Arc to be triggered as an event using paperboy. |
| process.cache("cache-this", "value") | This method will save a string value to the cache. |
| process.cache("cache-this") |  This method can also retrieve some cached value.  <br/> If no argument is sent, it will retrieve the last cached value for this microservice. |

