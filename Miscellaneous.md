# Debugging your script

If you'd like to see the details of every request that Artillery is sending, run it like:

```shell
DEBUG=http artillery ...
```

If you'd like to see every response that Artillery receives from the server, run with:

```shell
DEBUG=http:response artillery ...
```