```javascript
const manifest = {
  'My Microservice': {
    resource: `example`,
    description: `This is an example microservice.`
  }
};

arc(manifest);
```
* To include microservices in an Arc app you simply define the microservices in a **[manifest](https://github.com/altereagle/arc/wiki/Manifests)** and pass it as the first argument in your app.

> file: **/microservice/example/index.js**
```javascript
module.exports = () => `This is an example microservice module!`;
```
* Microservices must be separate files.  The default directory Arc looks for microservices is `/microservice`.  Add your microservice to this folder like this, `/microservice/example/index.js`.  The **resource** property in the manifest tells Arc the name of the folder that the microservice is in.
* If you want to change the default microservice folder, you can do so by adding and setting the **resourceFolder** property in the manifest for that microservice.

> ### **Whats Next?**
> [Using Arc Extensions](https://github.com/altereagle/arc/wiki/Using-Arc-Extensions)