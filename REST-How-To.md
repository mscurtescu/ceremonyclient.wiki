# How to use the REST interface with `curl` and `wget`

Make sure either `curl` or `wget` are installed on your system. You most likely will have to run these commands on the server, as you don't want to expose the REST port to the world.

In the examples below the REST post is assumed to be `8338`.

In order to present the output in a nicer way, it is piped through `jq`, but that part is optional. `jq` also allows you to query the output.

## Discovery

As far as I can tell the REST interface does not offer discovery, aka introspection.

Refer to the `NodeService` service description in [node/protobufs/node.proto](https://github.com/QuilibriumNetwork/ceremonyclient/blob/main/node/protobufs/node.proto) for available methods and corresponding request and respond structures.

## GetNodeInfo

`curl` request:
```shell
curl -X POST http://127.0.0.1:8338/quilibrium.node.node.pb.NodeService/GetNodeInfo
```

`curl` request with response piped through `jq`:
```shell
curl -sS -X POST http://127.0.0.1:8338/quilibrium.node.node.pb.NodeService/GetNodeInfo | jq
```

The `-sS` option is trimming the output down to only the actual JSON response.

`wget` request:
```shell
wget -O- -q --post-data '' http://127.0.0.1:8338/quilibrium.node.node.pb.NodeService/GetNodeInfo | jq
```

The `-O-` option directs the output to the console, and `-q` trims the output.
