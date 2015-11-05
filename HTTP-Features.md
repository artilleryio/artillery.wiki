# HTTP Features

## GET/POST/PUT/DELETE

Send a GET request:

```javascript
{"get": {"url": "/test"}}
```

POST some JSON:

```javascript
{"post":
  {
    "url": "/test",
    "json": {"name": "Hassy", "occupation": "software developer"}
  }
}
```

POST arbitrary data:

```javascript
{"post":
  {
    "url": "/test",
    "body": "name=hassy&occupation=software%20developer"
  }
}
```

## Set headers

You can set headers like this:

```javascript
{"get":
  {
    "url": "/test",
    "headers": {
      "X-My-Header": "123"
    }
  }
}
```

## Chain HTTP requests

You can parse responses and reuse those values them in subsequent requests.

In the following example, we POST to `/pets` to create a new resource, capture part
of the response (the id of the new resource) and store it in the variable `id`.
We then use that value in the subsequent request to load the resource and to
check to see if the resource we get back looks right.

```javascript
{"post":
  {
    "url": "/pets",
    "json": {"name": "Mali", "species": "dog"},
    "capture": {"json": "$.id", "as": "id"}
  }
},
{"get":
  {
    "url": "/pets/{{ id }}",
    "match": {"json": "$.name", "value": "{{ name }}"}
  }
}
```

By default, every response body is captured in the variable `$`, so the
example above could also be rewritten as:

```javascript
{"post":
  {
    "url": "/pets",
    "json": {"name": "Mali", "species": "dog"}
  }
},
{"get":
  {
    "url": "/pets/{{ $.id }}",
    "match": {"json": "$.name", "value": "{{ name }}"}
  }
}
```

**NOTE**: Only JSON is supported at the moment. Support for XML and arbitrary
regexps is in the works.

## Cookies

Cookies are remembered and re-used by individual virtual users. Custom cookies can be specified with `cookie` attribute in individual requests.

## TLS/SSL

By default, Minigun will reject self-signed certificates. You can disable this
behavior (for testing in a staging environment for example):

1. Pass --k (or --insecure) option to `minigun run` or `minigun quick`
2. By setting the `config.tls` property in your test script like so:

```javascript
{
  "config": {
    "target": "https://myapp.staging:3002",
    "tls": {
      "rejectUnauthorized": false
    }
    // ...
  },
  "scenarios": [
    // ...
  ]
}
```

## Dynamic payloads

You can create variables to use in your scenarios with values from an external CSV file.

Take this CSV file for example:

```csv
dog,Leo
dog,Figo
dog,Mali
cat,Chewbacca
cat,Puss
cat,Bonnie
cat,Blanco
pony,Tiki
```

Add `payload` to config:

```javascript
{
  "config": {
    "payload": {
      "fields": ["species", "name"]
    }
  }
}
```

This will make `species` and `name` variables available in scenario definitions.

Use those variables in your scenarios:

```javascript
{ "post": {"url": "/pets", "json": { "name": "{{ name }}", "species": "{{ species }}" }} }
```

Then tell `minigun` to use the payload file:

```shell
minigun run my_test.json -p pets.csv
```