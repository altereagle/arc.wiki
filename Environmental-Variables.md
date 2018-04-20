* Arc uses environmental variables by referencing a `.env` file that should be in the root directory of your project.
* Arc comes with a `.env.template` that shows the names of environmental variables that you should set.

### Best Practices
* Always add your `.env` file to your .gitignore file, this file is mean to be **private**!
* If you are creating an extension, or using a microservice that requires a different environmental variable, create a `.env.template` file that shows the name of that variable so that other developers can know the name of the variable they need to set.

### Example
* A `.env` file might look like this, but with the values set
```
ARC_APP_NAME=""
ARC_API_KEY=""
ARC_NEO4J=""
ARC_MONGODB=""
ARC_POSTGRES=""
ARC_PIVOTAL_TOKEN=""
ARC_PIVOTAL_PROJECT=""
ARC_GITHUB_REPO=""
ARC_GITHUB_WIKI=""
ARC_TRAVIS_BADGE_URL=""
ARC_TRAVIS_BADGE_IMG_URL=""
ARC_CODECLIMATE_BADGE_URL=""
ARC_CODECLIMATE_BADGE_IMG_URL=""
ARC_CODECLIMATE_COVERAGE_BADGE_URL=""
ARC_CODECLIMATE_COVERAGE_BADGE_IMG_URL=""
```


> ### **Whats Next?**
> [What Are Microservices?](https://github.com/altereagle/arc/wiki/What-are-Microservices)