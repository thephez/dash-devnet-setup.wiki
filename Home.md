# Dash Core
# Setup configuration file

To connect Dash Core to a devnet, you will need the following information:

1. The devnet’s `name`
1. The `IP address` of a node on the devnet
1. The `port` of a node on the devnet (default: 19999)
1. The `spork address` (Dash address associated with the private key that signs spork messages)
1. (Optional) The `spork key` (Private key for signing spork messages. Only required if you want to change spork settings from this node)

Once you have this information, create a configuration file to use when starting Dash Core in the following format:

```
devnet=<devnet name>

server=1 # Enables RPC
port=20001
rpcport=20002 # Required to use RPC (default: 19998)
 
rpcuser=<username> # Required to use RPC
rpcpassword=<password> # Required to use RPC

# Hard-coded first node
addnode=<IP:Port>

# Spork info
sporkaddr=<address> # Required to verify spork messages
sporkkey=<private key> # (Optional) Used to modify spork settings from this node
```

Example configuration file (devnet-example.conf):

```
devnet=example

port=20001

server=1 # Required if using RPC
rpcport=20002 # Required if using RPC
rpcuser=user # Required if using RPC
rpcpassword=pass # Required if using RPC

# Hard-coded first node
addnode=1.2.3.4:20001

sporkaddr=yeQJjbSLWMttWV1o1kbL539AgYpTdbv1D7
#sporkkey=
```

## Start Dash Core

To start Dash Core and connect to the devnet, simply run dashd or dash-qt with the `conf` parameter set to the configuration file created above:
`<path to binary> -conf=<path to configuration file>`

Example: `/usr/local/bin/dashd -conf=/home/dash/devnet-conf/devnet-example.conf`

Example (Qt): `/usr/local/bin/dash-qt -conf=/home/dash/devnet-conf/devnet-example.conf`

## Using JSON-RPC

You can interact with Dash Core via JSON-RPC. A list of the available RPCs can be [found here](https://dash-docs.github.io/en/developer-reference#rpc-summary-table).

### Dash-cli Example

`<path to dash-cli binary> -conf=<path to configuration file> <command>`

Example: `/usr/local/bin/dash-cli -conf=/home/dash/devnet-conf/devnet-example.conf getinfo`

### Python Example

The following example demonstrates how to retrieve the hash of block at a particular height ([`getblockhash` RPC info](https://dash-docs.github.io/en/developer-reference#getblockhash)):

```
import requests
import json

def main():
    url = "http://localhost:20002"
    headers = {'content-type': 'application/json'}

    rpc_user = "user"
    rpc_pass = "pass"

    # Example method
    payload = {
        "method": "getblockhash",
        "params": {
            "height": 25
            },
        "jsonrpc": "2.0",
        "id": 0,
    }
    
    response = requests.post(
        url, data=json.dumps(payload), headers=headers, auth=(rpc_user, rpc_pass)).json()

    print(response["result"])

if __name__ == "__main__":
    main()
```