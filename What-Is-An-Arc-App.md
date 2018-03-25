### Benefits
* Arc apps help you keep your app organized by separating similar functionality into microservices.
* Arc makes use of Node's multi-threaded architecture so that your system can be better optimized.
* Arc tracks metrics and automatically scales, manages resources, and distributes work.
* Arc is expandable using extensions.
* Arc microservies are compatible with other Arc apps, so you can share resources between projects easily.

### Requirements
#### Node
* Arc *requires* [Node 8](https://nodejs.org/en/blog/release/v8.0.0/) or higher.  You can download the [latest version of Node here](nodejs.org).
#### Redis
* Arc *requires* a [Redis](https://redis.io/) data store.  You can either install one on your machine.  Or connect to one remotely through a service like [Heroku](heroku.com) or [AWS(Amazon)](https://aws.amazon.com/redis/).
  * If you are connecting to a remote Redis server make sure to set the **PAPERBOY_REDIS_URL** in your `.env` file.
   * If you need to know more about environmental variables [look here.](https://github.com/altereagle/arc/wiki/Environmental-Variables)
* If you install Redis locally, **don't forget to start it up before running Arc.**
  * We recommend running Redis as a background service. 
  * `sudo service redis-server start`
* If you do not have a valid Redis connection you will see this error when trying to start Arc.
```
[ioredis] Unhandled error event: Error: connect ECONNREFUSED 127.0.0.1:6379                              
    at Object._errnoException (util.js:1041:11)                                                          
    at _exceptionWithHostPort (util.js:1064:20)                                                          
    at TCPConnectWrap.afterConnect [as oncomplete] (net.js:1153:14)
```