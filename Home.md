Welcome to the financial-portfolios wiki!

# Launch Docker images individually

This is not the recommend way to deploy this project, but it is up to you!

## Launch MongoDB docker

1. Pull the mongo image

> `$ docker pull mongo`

2. Run the mongo image

> `$ docker run -p 27017:27017 --restart unless-stopped --name mongodb -v data:/data/db --rm -d mongo --bind_ip 0.0.0.0`

3. Check its status, by running the command below and record the value of the `Gateway` IP address (something like 172.17.0.1)

> `$ docker inspect mongodb`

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

