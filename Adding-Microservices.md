* To include microservices in an Arc app you simply define the microservices in a **manifest** and pass it as the first argument in your app.
* Microservices must be separate files.  The default directory Arc looks for microservices is `/microservice`.  Add your microservice to this folder like this, `/microservice/example/index.js`.  The **resource** property in the manifest tells Arc the name of the folder that the microservice is in.  If you want to change the default microservice folder, you can do so by adding and setting the **resourceFolder** property in the manifest for that microservice.

```javascript
const arc = require(`arcms`);

const manifest = {
  'My Microservice': {
    resource: `example`, // This will look for an index.js in, /microservice/example
    description: `This is an example microservice.`
  }
};

arc(manifest);
```