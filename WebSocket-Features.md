## WebSocket features

Set the `"engine"` field of a scenario to `"ws"` to enable WS support (the
default engine is `"http"`).

```javascript
{
  "config": {
      "target": "ws://echo.websocket.org",
      "phases": [
        {"duration": 20, "arrivalRate": 10}
      ]
  },
  "scenarios": [
    {
      "engine": "ws",
      "flow": [
        {"send": "hello"},
        {"think": 1},
        {"send": "world"}
      ]
    }
  ]
}
```

**NOTE**: Support for matching and reusing responses is under development.
