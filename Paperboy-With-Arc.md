### Arc and Paperboy

```javascript
const Paperboy = require(`paperboy-communicator`);
const paperboy = new Paperboy({connectionName: `example`});
```
* A developer can uses a package called paperboy for intersystem communication and data storage between microservices.

```javascript
paperboy.on(`protocol://my-microservice`, (data) => {
  console.log(data); // "Hello World!" is logged to the console
});
```
* Paperboy can listen to events from a microservice by using the protocol and the microservice name

```javascript
paperboy.trigger(`protocol://`, `Hi Microservice!`);
```
* Paperboy can send data to microservices by using the protocol
* The protocol and microservice name are determined in the configurations settings for the microservice.
* The best time to try to communicate to and between microservices is after Arc has started.
