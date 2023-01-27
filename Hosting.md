You will need a reasonably modern version of Node.js and NPM to run the bot.

First, clone the repository to the location you'd like to run the bot from.

```bash
git clone https://github.com/JacenBoy/andrew.git
cd andrew
```

Now, download and install the required packages from NPM.

```bash
npm install
```

Copy `config.json.example` to `config.json` and fill in the homeserver and access token. Also fill the `ownerID` with your own Matrix ID. Once this is complete, you can run the bot`.

```bash
npm start
```

To keep the bot running long-term, you may want to look into running it using systemd units or a solution such as PM2.