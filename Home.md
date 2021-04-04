# Development Guide

This wiki contains further information on the deployment of the application, but for experts only.

# Launch Docker images individually

This is not the recommend way to deploy this project, but it is up to you!

## Launch MongoDB docker

##### Pull the mongo image and run it

```
$ docker pull mongo
$ docker run -p 27017:27017 --restart unless-stopped --name mongodb -v data:/data/db -d mongo --bind_ip 0.0.0.0
```

##### Check its status

Run the command below and record the value of the **Gateway** IP address (something like 172.17.0.x)

```
$ docker inspect mongodb
...
          "NetworkID": "e87dac2b72c4cd8f65c5617927b6c6f80c402c34f223c25360a920861b90874d",
          "EndpointID": "d19d20b88e66aac80421463e1aced839a1113394c57ad75564521fdd91a4afa6",
-->       "Gateway": "172.17.0.1",
          "IPAddress": "172.17.0.3",
          "IPPrefixLen": 16,
          "IPv6Gateway": "",
          "GlobalIPv6Address": "",
          "GlobalIPv6PrefixLen": 0,
          "MacAddress": "02:42:ac:1a:00:03",
          "DriverOpts": null
        }
      }
    }
  }
]
$
```



## Launch Financial Portfolios docker

**You must have your Alpha Vantage API key ready.**

1. Clone the repository

2. `cd` to its directory

> `$ docker build -t financial-portfolios .`

3. Run the docker image

> `docker run -d -p 9999:3000 -e AVAK=XYZ0123456789 --restart unless-stopped --name financial-portfolios financial-portfolios`

# TODO

* *portfolios/:pid/asset/create (GET and POST)*
* portfolios/:pid/asset/remove (POST)
* portfolios/:pid/asset/:aid (GET)

### Transaction

A Transaction can be of type *buy*, *sell*, *dividend* and *split*.

* portfolios/:pid/asset/:aid/transaction/create (GET and POST)
* portfolios/:pid/asset/:aid/transaction/remove (POST)
* portfolios/:pid/asset/:aid/transaction/:tid (GET)
* portfolios/:pid/asset/:aid/transaction/:tid/update (GET and POST)

## Watchlists

Display the watchlist and its exchange data.

### Watchlist

A watchlist contains a list of exchange data entries.

* ~~watchlists/create (GET and POST)~~
* watchlists/remove (POST)
* *watchlists/:wid (GET)*

### Exchange data entry

An Exchange data entry can be a *stock*, *crypto* or *cash*.

* watchlists/:wid/entry/create (GET and POST)
* watchlists/:wid/entry/remove (POST)
* watchlists/:wid/entry/:eid (GET)

# Exchange Data

Exchange data must be stored in their own tables.

1. overview
2. intraday
3. daily

These tables are not accessible from the outside.

A data entry is added whenever this stock is referenced in either a watchlist data or a portfolio asset. Data is retrieved from _some site_ and stored.

Data is refreshed every minute only, and must be triggered via a show (portfolios only), portfolio GET, asset GET, watchlist GET and data GET.

For now, data is never deleted.

# Currency Exchange Rate

This must also be supported.

