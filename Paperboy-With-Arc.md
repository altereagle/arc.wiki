### Arc and Paperboy

```javascript
const Paperboy = require(`paperboy-communicator`);
const paperboy = new Paperboy();
```
* A developer can uses a package called paperboy for intersystem communication and data storage between microservices.

```javascript
paperboy.on(`my-microservice`, (data) => {
  console.log(data); // "Hi Microservice!" is logged to the console
});
```
* Paperboy can listen to events from a microservice by using the title of the microservice

```javascript
paperboy.trigger(`@my-microservice`, `Hi Microservice!`);
```

* The best time to try to communicate to and between microservices is after Arc has started.
* Paperboy (like Arc) uses **Redis**

> ### **Whats Next?**
> [Fill This In](url)