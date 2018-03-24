### Microservices are Modules
> path: **/microservice/example/index.js**
```javascript
module.exports = () => {
  return `This module says hi!`;
};
```
* A microservice can be thought of as a module that is responsible for one kind of thing.
* In the context of Arc, a module is a [Node module](https://nodejs.org/api/modules.html) with a function set to the **exports** property.
