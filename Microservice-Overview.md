```javascript
module.exports = () => {
  return `This module says hi!`;
};
```
* A microservice can be thought of as a module that is responsible for one kind of thing.
* In the context of Arc, a module is a [Node module](https://nodejs.org/api/modules.html) with a function set to the **exports** property.

### Manifest
* In order to include microservices in an App, the microservices needs to be referenced in a manifest.
* A manifest contains settings for microservices.
* A manifest is a standard JavaScript object.
```javascript
{
  'My Microservice': {
    resource: `example`,
    description: `This is an example microservice.`
  }
}
```