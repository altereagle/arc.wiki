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

> /microservice/example
```javascript
module.exports = ({incoming}) => {
  const {data} = incoming;
  console.log(data); // "Hi Microservice!" is logged to the console
  return "Hello World!";
};
```
* Microservices created by Arc will listen and respond to events sent by paperboy

> /app.js
```javascript
const arc          = require(`arcms`);
const config       = {
  'My Microservice': {
    protocol   : `protocol://`,
    resource   : `example`,
    description: `This is a basic microservice example`
  }
};
arc(config)
  .then(() => {
    // ... do paperboy things here
  });
```
* The protocol and microservice name are determined in the configurations settings for the microservice.
* The best time to try to communicate to and between microservices is after Arc has started.
