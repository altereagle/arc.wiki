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