# HTTP Features

## Reference

Each object in the `flow` array contains one key representing the HTTP method (`get`, `put`, `post` and `delete` are supported), and the value is an object describing the request, supporting the following keys:

- `url` - the request URL; it will be appended to the `target` but can be fully qualified also
- `json` - a JSON object to be sent in the request body
- `body` - arbitrary data to be sent in the request body
- `headers` - a JSON object describing header key-value pairs
- `cookie` - a JSON object describing cookie key-value pairs
- `capture` - use this to capture values from the JSON response body of a request and store in variables
- `match`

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

```javascript
{"get":
  {
    "url": "/pets/",
    "cookie": {
      "saved": "tapir,sloth"
    }
  }
}
```

## TLS/SSL

By default, Artillery will reject self-signed certificates. You can disable this
behavior (for testing in a staging environment for example):

1. Pass --k (or --insecure) option to `artillery run` or `artillery quick`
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

## Inline variables

Variables can defined in the `config.variables` section of a script and used in subsequent request templates.

```javascript
{
  "config": {
    "target": "http://app01.local.dev",
    "phases": [ {"duration": 300, "arrivalRate": 25} ],
    "variables": {
      "postcode": ["SE1", "EC1", "E8", "WH9"],
      "id": ["8731", "9965", "2806"]
    }
  }
}
```

The variables can then be used in templates as normal with for example `{{ id }}` and `{{ postcode }}`.


## Variables from a file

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

Then tell `artillery` to use the payload file:

```shell
artillery run my_test.json -p pets.csv
```

## Loop through a number of requests

You can use the `loop` construct to loop through a number of requests in a scenario. For example, each virtual user will send 100 `GET` requests to `/` with this scenario:

```javascript
{
  "config": {
    // config here
  },
  "scenarios": [
    {
      "flow": [
        {
          "loop": [
            {"get": {"url": "/"}}
          ],
          "count": 100
        }
      ]
    }
  ]
}
```

If count is omitted, the loop will run indefinitely.

`loop` is an array - any number of requests can be specified. Variables, cookie and response parsing will work as expected.