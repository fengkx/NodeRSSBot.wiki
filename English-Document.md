# NodeRSSBot

Yet Another telegram RSSBot. But this time in Node.js.

# Support version

RSS is parsered using [rss-parser](https://www.npmjs.com/package/rss-parser)

# Usage

```
/rss       - show subscriptions，add raw to show links
/sub       - subscribe a RSS: /sub http://example.com/feed.xml automatically detecting RSS feed is supported
/unsub     - unsubscribe a RSS: /unsub http://example.com/feed.xml or by keyboard
/unsubthis - reply a message from a RSS feed to unsubscribe it
/allunsub  - unsubscribe all feeds
/export    - export subscriptions to opml file
/viewall   - view all subscriptions and number of subscribers need to enable in settings
/import    - reply this message a opml file to import(in group)
/lang      - change language
/heath     - show the heath of actively subscribed feed
```

Automatically detecting RSS feed ，you can use `/sub https://www.fengkx.top` rather than `/sub https://www.fengkx.top/atom.xml`

You can send multi feeds directly to subscribe in private chat(split by line)

You can add channel id to subscribe a feed for a channel in private chat after adding the bot as administrator
for example `/sub <channel id > <feed url>` (channel id is start with @)

You can send a opml file directly to import feed in private chat
use `/import` in the group

for channel, import send a opml file name by channel id with a opml suffix name in private chat for example `@myChannel.opml`

viewall can only be used in private chat

# Depolyment

## Docker

### Use autobuild docker image(Recommended)

After install docker

1. Run`docker pull fengkx/node_rssbot`
1. Run `docker run --name rssbot -d -v <directory to store database file>:/app/data/ -e RSSBOT_TOKEN=<YOUR_TGBOT_TOKEN> fengkx/node_rssbot`

for exmaple `docker run --name rssbot -d -v /var/data:/app/data/ -e RSSBOT_TOKEN=123456:abcdef123456-U fengkx/rssbot`

### Build docker locally

1. Install Docker
1. clone this repository `git clone https://github.com/fengkx/NodeRSSBot.git`
1. Run `docker build .` then you will get a image id
1. Run`docker run --name rssbot -d -e RSSBOT_TOKEN=<YOUR_TGBOT_TOKEN> <YOUR_IMAGE_ID>`

for example `docker run --name rssbot -d -e RSSBOT_TOKEN=123456:abcdef123456-U fd54321bff2`

## PM2

1. Node.js and npm installed
1. clone this repository `git clone https://github.com/fengkx/NodeRSSBot.git`
1. Set the `RSSBOT_TOKEN` environment variable or set it in config.ts
1. Install dependencies run `npm i` in the root directory of the repository
1. Build it `npm run build`
1. If you want to save some space, you can choose to run `npm prune --production` to remove devDependencies
1. Run `pm2 start npm --name node_rssbot -- start` (recommend) or `npm start`

**Note that NODE_PRODUTION environment should be set**

# Setting

**All setting can be set by either environment variable or in `config.ts`. You need to build again after changing ts file**

| setting            | env                 | default/require                                                | description                                                                  |
| ------------------ | ------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| token              | RSSBOT_TOKEN        | **require**                                                    | [telegram bot token](https://core.telegram.org/bots#3-how-do-i-create-a-bot) |
| db_path            | RSSBOT_DB_PATH      | data/database.db                                               | path to store database file                                                  |
| lang               | RSSBOT_LANG         | zh-cn                                                          | language                                                                     |
| item_num           | RSSBOT_ITEM_NUM     | 10                                                             | send at most ? latest item                                                   |
| fetch_gap          | RSSBOT_FETCH_GAP    | 5m                                                             | fetch gap                                                                    |
| notify_error_count | NOTIFY_ERR_COUNT    | 5                                                              | error count when it will notfiy                                              |
| view_all           | RSSBOT_VIEW_ALL     | false                                                          | enable or not                                                                |
| UA                 | RSSBOT_UA           | 'Mozilla/5.0 NodeRSSBot(https://github.com/fengkx/NodeRSSBot)' | user-agent of requrest                                                       |
| cocurrency         | RSSBOT_CONCURRENCY  | 200                                                            |
| proxy.protocol     | PROXY_PROTOCOL      | null                                                           | proxy protocol http/https/socks                                              |
| proxy.host         | PROXY_HOST          | null                                                           | proxy host                                                                   |
| proxy.port         | PROXY_PORT          | null                                                           | proxy port                                                                   |
| resptimeout        | RSSBOT_RESP_TIMEOUT | 40(s)                                                          | proxy port                                                                   |
| allow_list         | RSSBOT_ALLOW_LIST   | null                                                           | allow list by [user id](https://t.me/userinfobot) splited by comma           |

fetch_gap can be set in how many minutes or hours。m for minute， h for hour

for example, 5m means every 5 minutes， 1h means every 1 hour

# i18n

translate the file in `i18n` in another yaml and make a pull request (๑•̀ㅂ•́)و✧

## support language

set `lang` setting using one of the languages in [I18N](https://github.com/fengkx/NodeRSSBot/tree/master/i18n)
