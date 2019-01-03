Requirements
 - Node.js - Tested versions: 8.9.4 (recommended), 10.13.0
 - Redis

Setup:
1. Clone repo: `git clone https://github.com/sunny-lan/ksut-server.git`
2. Go into repo: `cd ksut-server`
3. Run `npm install` to install dependencies. (You may use `yarn install` or `pnpm install` as well). `pnpm` is recommended as it is the fastest.
4. Edit configuration files
5. Run `node index` to start server

## Config files

### config/config.json

Edit `defaultPort` to the port you would like the server to listen on

### db/redis-config.json

Edit `url` to the url of your Redis server. An example of a valid URL is `redis://localhost:6379`

