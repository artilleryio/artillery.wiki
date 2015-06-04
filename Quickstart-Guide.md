# Quickstart Guide

## Install

**minigun** is available via [npm](http://npmjs.org).

If you already have Node.js installed, you can install Minigun by running:

`npm install -g minigun`

### Installing Node.js and npm

If you need to install Node.js and npm, you can do it by running:

`apt-get install nodejs npm nodejs-legacy` on Ubuntu

or `brew install node` on OSX

## Run

You can run a test script described in `hello.json` with:

`minigun run hello.json`

Where `hello.json` is your tests script that contains something like:

```javascript
{
  "config": {
      "target": "http://127.0.0.1:3000",
      "phases": [
        { "duration": 120, "arrivalRate": 10 }
      ],
      "defaults": {
        "headers": {
          "content-type": "application/json",
          "x-my-service-auth": "987401838271002188298567"
        }
      }
  },
  "scenarios": [
    {
      "flow": [
        { "get": {"url": "/test"}}
      ]
    }
  ]
}
```

In this script, we specify that we are testing a service running on `127.0.0.1:3000` which will be talking to over HTTP (HTTPS is also supported, and support for WebSocket is on the roadmap). We define one load phase, which will last 120 seconds with 10 new virtual users arriving every second (on average).

Then we define one possible scenario for every new virtual user to pick from, which consists of one GET request.

## Intermediate stats & report

TODO

## Next

TODO