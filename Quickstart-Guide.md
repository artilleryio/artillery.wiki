# Quickstart Guide

## Install Artillery

**Artillery** is available via [npm](http://npmjs.org).

If you already have Node.js installed, you can install Artillery by running:

`npm install -g artillery`

**Need to install Node.js?**

If you need to install Node.js and npm, you can do it by running:

- `apt-get install nodejs npm nodejs-legacy` on Ubuntu
- `yum install nodejs` on CentOS
- `brew install node` on OSX
- `pacman -S nodejs` on ArchLinux

**Important**: Artillery requires Node.js v4 or higher.

## Run a quick test

Artillery has a `quick` mode which allows you to use it for ad-hoc testing (in a manner similar to `ab`).

```
artillery quick --duration 60 --rate 20 http://my.app.dev/api/resource
```

Will send 20 GET requests to `http://my.app.dev/api/resource` for 60 seconds.

Artillery will print stats as it's running the test, and an aggregate summary at the end. It will looks like something like this:

```
Complete report @ 2015-10-19T19:31:03.945Z
  Scenarios launched: 1141
  Scenarios completed: 1141
  Number of requests made: 1141
  RPS: 18.85
  Request latency:
    min: 327.29
    max: 1401.63
    median: 334.35
    p95: 442.13
    p99: 625.12
  Scenario duration:
    min: 329.2
    max: 1915.31
    median: 337.68
    p95: 456.2
    p99: 945.86
  Codes:
    200: 1141
```

## Run a more complex script

You can run a more complex test script in a YAML or JSON file (e.g. `hello.yml`) with:

```
artillery run hello.yml
```

Where your `hello.yml` contains this:

```yml
config:
  target: 'http://127.0.0.1:3000'
  phases:
    - duration: 120
      arrivalRate: 10
  defaults:
    headers:
      content-type: application/json
      x-my-service-auth: '987401838271002188298567'

scenarios:
  - flow:
    - get:
        url: "/test"
```

Or the *double-quote-heavy* equivalent JSON version — `hello.json`:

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

In this script, we specify that we are testing a service running on `127.0.0.1:3000` which will be talking to over HTTP. We define one load phase, which will last 120 seconds with 10 new virtual users arriving every second (on average).

Then we define one possible scenario for every new virtual user to pick from, which consists of one GET request.

## Next

1. Generate a graphical report
  Create a report from the JSON stats file that Artillery outputs for a test run with:
  ```
  artillery report report.json
  ```
2. Read about [scripting more complex scenarios](https://github.com/shoreditch-ops/artillery/wiki/HTTP-Features) with Artillery.
