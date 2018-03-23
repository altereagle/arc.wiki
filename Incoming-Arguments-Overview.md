### Incoming Arguments
* Microsevice modules are always sent some additional information
```javascript
module.exports = ({settings = {}, incoming = {}}) => {
  const {protocol, path, data} = incoming;
};
```

| argument | description |
| --- | --- |
| settings | The settings that were set in the config for this microservice. |
| incoming | An object containing incoming information for this microservice. |
| incoming.protocol | The protocol that was set in the config for this microservice. |
| incoming.path | The protocol path that was used when calling this microservice. |
| incoming.data | Any data that was sent when calling this microservice. |