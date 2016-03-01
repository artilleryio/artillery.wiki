```
            _   _ _ _
  __ _ _ __| |_(_) | | ___ _ __ _   _
 / _` | '__| __| | | |/ _ \ '__| | | |
| (_| | |  | |_| | | |  __/ |  | |_| |
 \__,_|_|   \__|_|_|_|\___|_|   \__, |
                                |___/
```

# Artillery Wiki

## Artillery In A Hundred Words

**Problem**: You have a web application / API / microservice. You need to know how it behaves under high load.

**Solution**: Artillery.

Artillery is a *load-generator* with multiple protocol support (HTTP, WebSockets). It works by generating *virtual users* that connect to the target application and run through scripted *scenarios*. It provides support for scripting complex transactional behavior, and also has a `quick` mode for ad-hoc testing. It provides detailed statistics to help you analyse the performance of your application. It is capable of generating high-loads on modest hardware, is written in Node.js and is open-source.

## Table Of Contents

- [Quickstart Guide](Quickstart-Guide)
- [Artillery CLI Reference](Artillery-CLI-Reference)
- [Scripting Reference](Reference)
- [HTTP Features](HTTP-Features)
- [WebSocket Features](WebSocket-Features)
- [Miscellaneous](Miscellaneous)