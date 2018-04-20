```javascript
module.exports = () => {
  process.send(`hello!`);
  process.cache(`key`, `value`);
  process.cache(`key`);
  process.paperboy.on('some-event', ()=>{});
  process.paperboy.trigger('some-event');
};
```

* Arc adds methods to the process global.
* These additional methods are **available only within Arc microservices**.

| method | description |
| --- | --- |
| process.**send()** | This method will send data to Arc to be triggered as an event using paperboy. |
| process.**cache("key", "value")** | This method will save a string value to the cache. |
| process.**cache("key")** |  This method can also retrieve some cached value by key.  <br/> *If no argument is sent, it will retrieve the last cached value for this microservice.* |
| process.**paperboy** |  This is a reference to the intersystem communication method, paperboy. <br/> *["How to use Paperboy"](https://github.com/altereagle/arc/wiki/Paperboy-With-Arc)* |

> ### **Whats Next?**
> [Outgoing Data](https://github.com/altereagle/arc/wiki/Outgoing-Data)