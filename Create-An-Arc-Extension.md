```javascript
const arc = require(`arcms`);

const extension = ({paperboy, microservices, options}) => {
  return Promise.resolve(`My Arc Extension!`);
};

arc.addExtension(extension, options);
```
* Extensions are functions.
* When an extension is added to Arc, they are sent a few arguments:
  * An instance of paperboy
  * The microservices the Arc app is managing
  * Any options that were passed when the extension was added to Arc
* Extensions are run when the Arc app is started using `arc()`.

> ### **Whats Next?**
> [How To Use Paperboy](https://github.com/altereagle/arc/wiki/How-To-Use-Paperboy)
