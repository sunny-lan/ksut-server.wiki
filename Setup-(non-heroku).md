Requirements
 - Node.js version 8.9.4
 - Redis database

Setup:
1. Clone repo, and go into folder
2. Run `yarn install` to install dependencies
3. Set environment variables:
```
PORT - the port to listen on
REDIS_URL - full url of redis database
Example of valid Redis URL:
redis://h:asdfqwer1234asdf@ec2-111-1-1-1.compute-1.amazonaws.com:111
```
4. Run `node index` to start server
