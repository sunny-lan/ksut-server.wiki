Requirements
 - Node.js version 8.9.4
 - Redis

Setup:
1. Clone repo: `git clone https://github.com/sunny-lan/ksut-server.git`
2. Go into repo: `cd ksut-server`
3. Run `yarn install` to install dependencies. (You may use `npm install` or `pnpm install` as well).
4. Configuration files:

**config/config.json** - edit `defaultPort` to the port you would like the server to listen on

**db/redis-config.json** - edit `url` to the url of your Redis server. An example of a valid URL is `redis://h:asdfqwer1234asdf@ec2-111-1-1-1.compute-1.amazonaws.com:111`

4. Run `node index` to start server
