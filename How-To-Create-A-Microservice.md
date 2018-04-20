1. Create a folder called `microservice`
2. Within that folder create a folder with the **name** of the microservice
3. Within the folder that is the name of the microservice, create an `index.js` file
4. Create a node module that exports a function. This is your microservice.  It can do whatever you want it to do.
> file: **/microservice/example/index.js**
```javascript
module.exports = () => {
  return `Hello, World!`
};
```

> ### **Whats Next?**
> [How To Create An Arc Extension](https://github.com/altereagle/arc/wiki/How-To-Create-An-Arc-Extension)