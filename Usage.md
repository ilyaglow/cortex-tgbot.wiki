# Configuration

Cortexbot is configured using three environment variables:

* `CORTEX_BOT_PASSWORD` defines the password that you would like to use to access cortexbot
* `CORTEX_LOCATION` is the actual url for your Cortex instance
* `TGBOT_API_TOKEN` that you can obtain from [BotFather](https://core.telegram.org/bots#6-botfather)
* `CORTEX_TIMEOUT` defines timeout duration for Cortex job in a [Go's duration string format](https://golang.org/pkg/time/#ParseDuration). Defaults to 5 minutes.

If you want to give few users access to cortexbot _initially_ without a password you can create a boltdb storage file - just place their telegram usernames as a keys with any value to `users` bucket.

You can easily mount this storage file to a docker version too!

# Ways to start bot

## Prebuilt binary

Check out [releases page](https://github.com/ilyaglow/cortex-tgbot/releases)

## Docker

An example [docker-compose.yml](https://github.com/ilyaglow/cortex-tgbot/blob/master/docker-compose.yml) file is included.

If you want to persist the list of users who have access to a cortexbot you should mount boltdb storage file to the same folder where a cortexbot binary actually runs from.

## Build from sources

Assuming you have installed go version (at least version 1.5):
```
go get -u github.com/ilyaglow/cortex-tgbot/cmd/cortexbot
```

That's all, you should now have a compiled binary at `$GOPATH/bin/cortexbot`