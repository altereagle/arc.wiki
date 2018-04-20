> file: **/microservice/example/index.js**
```javascript
module.exports = () => {
  return `This is my microservice module!`;
};
```
* Every Arc app requires at least one microservice.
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

* You can now run this App using node. `node app.js`
* *Make sure Redis is running `sudo service redis-server start`*


> ### **Whats Next?**
> [Microservice Overview](https://github.com/altereagle/arc/wiki/Microservice-Overview)