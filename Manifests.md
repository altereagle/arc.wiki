### Manifest
* In order to include microservices in an App, the microservices **needs to be referenced in a manifest**.
* A manifest contains settings for microservices.
* A manifest is a standard JavaScript object.
* The root keys of the manifest, `{'key':{}}` are used as the **names of the microservices**.

### Manifest Examples
```javascript
{
  'My Microservice': {
    resource: `example`,
    description: `This is an example microservice.`
  }
}
```
* This is an example of a manifest ☝️ 

```javascript
{
  'A Microservice': {
    resource: `does-something`,
    description: `This is a microservice that does something.`
  },
  'Another Microservice': {
    resource: `does-something-different`,
    description: `This one does something different.`
  },
}
```
* This is an example of a manifest with multiple microservices ☝️ 

```javascript
{
  'My Complex Microservice': {
    protocol   : `my-protocol://`,
    paths      : [
      `do-something`,
      `do-something-else`
    ],
    resource   : `complex_example`,
    resourceFolder: `/custom_microservices`,
    description: `This is an example of a complex microservice.`,
    count      : 1,
    maxLoad    : 10,
    startOnline: true,
    settings   : {'a custom':`setting to pass to the microservice`}
  }
}
```
* This is an example manifest with all the possible microservice manifest options set ☝️ 

### Manifest Options
| option | data type | description |
| --- | --- | --- |
| protocol | *string* | The protocol represents the event route for transmitting microservice data around the system. |
| paths | *array* | Paths can be read by the microservice when data is received, allowing a way for the microservice to do different things. |
| resource | *string* | The name of the folder the microservice is in. |
| resourceFolder | *string* | A custom name of the folder that contains the microservice folders. |
| description | *string* | A human readable description of what the microservice does. |
| count | *number* | The minimum number of processes that should be running for this microservice. |
| maxLoad | *number* | The maximum amount of requests this microservice can take on before queuing requests. |
| startOnline | *boolean* | Determines whether or not the processes should start booted, or wait till it receives data to boot the first time. |
| settings | *anything* | Custom data to send to the microservice that the microservice will receive with every request. |