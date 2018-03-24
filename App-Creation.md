* TODO: How to create an App using Arc
* TODO: Link to app examples
* TODO: Show process list when an App is running
* TODO: Explain that redis has to be turned on
* TODO: Explain `.env`

### Simple Example App
* Every Arc app requires at least one microservice.

> file: **/microservice/example/index.js**
```javascript
module.exports = () => {
  return `This is my microservice module!`;
};
```
* A microservice is separate node module created in a `microservice` folder by default.

> file: **/app.js**
```javascript
const arc = require(`arcms`);

const manifest = {
  'My Microservice': {
    resource: `example`,
    description: `This is an example microservice.`
  }
};

arc(manifest)
  .then(() => {
    console.log(`This App is Online!`);
  });
```

* You can now run this Basic Arc app using node. `node app.js`