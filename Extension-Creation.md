```javascript
const arc = require(`arcms`);

const extension = ({paperboy, microservices, options}) => {
  return Promise.resolve(`My Arc Extension!`);
};

arc.addExtension(extension, options);
```
* Extensions are functions.
* They are sent an instance of paperboy, the microservices the Arc app is managing, and any options that were passed when the extension was added.
* Extensions are run when the Arc app is started using `arc()`.
