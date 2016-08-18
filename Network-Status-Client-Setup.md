# Network Status Monitoring

The [Jumbucks-EE network status monitor](https://jbs-ee.sigwo.com) was forked from the [Ethereum (centralised) network status monitor](https://ethstats.net) (known sometimes as "eth-netstats") is a web-based application to monitor the health of the testnet/mainnet through a group of nodes.

## Listing

To list your node, you must install the client-side information relay, a node module. Instructions given here work on Ubuntu (Mac OS X follow same instructions, but sudo may be unnecessary). Other platforms vary (please make sure that nodejs-legacy is also installed, otherwise some modules might fail). 

Clone the git repo, then install pm2:

```
git clone https://github.com/sigwo/etc-net-intelligence-api
cd etc-net-intelligence-api
npm install
sudo npm install -g pm2
```

Then edit the `app.json` file in it to configure for your node:

- alter the value to the right of `LISTENING_PORT` to the jbsee listening port (default: 30303)
- alter the value to the right of `INSTANCE_NAME` to whatever you wish to name your node;
- alter the value to the right of `CONTACT_DETAILS` if you wish to share your contact details
- alter the value to the right of `RPC_PORT` to the rpc port for your node (by default 8588 for both cpp and go);
- and alter the value to the right of `WS_SECRET` to the secret (you'll have to get this off [helloWorld]).

JBS-EE (gjbsee) must be running with rpc enabled.
```
gjbsee --rpc
```
the default port (if one is not specified) for rpc under gjbsee is 8588

Finally run the process with:

```
pm2 start app.json
```

Several commands are available:

- `pm2 list` to display the process status;
- `pm2 logs` to display logs;
- `pm2 gracefulReload node-app` for a soft reload;
- `pm2 stop node-app` to stop the app;
- `pm2 kill` to kill the daemon.
   
### Updating
In order to update you have to do the following:
- `git pull` to pull the latest version
- `sudo npm update` to update the dependencies
- `pm2 gracefulReload node-app` to reload the client   
   
   
***   

## [Coming Soon] Auto-installation on a fresh Ubuntu install
Fetch and run the build shell. This will install everything you need: latest ethereum - CLI from develop branch (you can choose between gjbsee), node.js, npm & pm2.

```bash
bash <(curl https://raw.githubusercontent.com/Machete3000/etc-net-intelligence-api/master/bin/build.sh)
```

### Configuration
Configure the app modifying [app.json](https://github.com/sigwo/etc-net-intelligence-api/blob/master/app.json.example). Note that you have to modify the backup `app.json` (to allow you to set your env vars without being rewritten when updating).

```js
"env":
	{
		"NODE_ENV"        : "production", // tell the client we're in production environment
		"RPC_HOST"        : "localhost", // eth JSON-RPC host the default is 8588
		"RPC_PORT"        : "8588", // eth JSON-RPC port
		"LISTENING_PORT"  : "30303", // eth listening port (only used for display)
		"INSTANCE_NAME"   : "", // whatever you wish to name your node
		"CONTACT_DETAILS" : "", // add your contact details here if you wish (email/skype)
		"WS_SERVER"       : "ws://rpc.bemining.net", // path to etc-netstats WebSockets api server
		"WS_SECRET"       : "hellWorld", // WebSockets api server secret used for login
	}
```

### Run

Run it using pm2:

```bash
cd ~/bin
pm2 start processes.json
```

gjbsee must be running with rpc enabled.

```
gjbsee --rpc
```
the default port (if one is not specified) for rpc under gjbsee is 8588

### [Coming Soon] Updating
To update the API client use the following command:

```bash
~/bin/www/bin/update.sh
```

It will stop the current netstats client processes, automatically detect your JBS-EE implementation and version, update it to the latest develop build, update netstats client and reload the processes.
