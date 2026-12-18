# TRUF.NETWORK Node Configuration Guide

This guide outlines essential configurations for TRUF.NETWORK Node operators. We'll use `kwild` to generate the initial configuration file.

## Node ID Format

Node IDs in TRUF.NETWORK follow the format: `<public key>#<key type>@<IP address>:<port>`

You can find your node's public key and key type by running:
```bash
kwild key info --key-file ./your-config-dir/nodekey.json
```

Note: Replace `./your-config-dir` with your actual node configuration directory path.

## Database Configuration

Kwil provides a pre-configured PostgreSQL Docker image for quick setup:

```bash
docker run -p 5432:5432 --name tn-postgres -e "POSTGRES_HOST_AUTH_METHOD=trust" \
    -v tn_data:/var/lib/postgresql/data \
    kwildb/postgres:latest
```

### Installing pg_dump for State Sync

State sync functionality requires the `pg_dump` utility for creating and restoring database snapshots. Here's how to install it:

For Ubuntu/Debian:
```bash
sudo apt-get update
sudo apt-get install postgresql-client-16
```

For CentOS/RHEL:
```bash
sudo yum install postgresql16
```

For macOS (using Homebrew):
```bash
brew install postgresql@16
```

Verify the installation:
```bash
pg_dump --version
```

This should show PostgreSQL version 16.x.x. The `pg_dump` utility is essential for:
- Creating database snapshots for state sync
- Restoring snapshots during node synchronization
- Ensuring consistent state across the network

## Network Configuration

### Genesis File

```
-g, --genesis string   Path to genesis file
```

You should use this option to specify the genesis file provided in the `configs/network/v2` directory of the truf-node-operator repository. This is crucial for joining the correct network.

- The genesis file is mandatory for joining an existing TRUF.NETWORK.
- It defines the initial state of the blockchain, including initial validators and other network parameters.
- Using the correct genesis file ensures your node starts with the same state as other nodes in the network.

Example usage:

```bash
kwild setup init --genesis ./configs/network/v2/genesis.json \
  --p2p.bootnodes "1fb91e9aa09d0e4467e1c42883a7ea7e89aaf8dfe3ccec1990096e058907f7e9#ed25519@node-1.mainnet.truf.network:26656,66a720f322c30018bebc0ee4efa013a8e5982ea75cea27453eaad5cc8bfc5435#ed25519@node-2.mainnet.truf.network:26656" \
  --state-sync.enable \
  --state-sync.trusted-providers "1fb91e9aa09d0e4467e1c42883a7ea7e89aaf8dfe3ccec1990096e058907f7e9#ed25519@node-1.mainnet.truf.network:26656" \
  --root ./my-node-config
```

A new node needs the two state sync flags: with an empty database and state sync off, it stops with `snapshot file not provided`. See [Peer Configuration](#peer-configuration). Add any other flags from the sections below to the same command.

### Listening Addresses

```
--rpc.listen                        JSON-RPC listen address (default "0.0.0.0:8484")
--p2p.listen string                 P2P listen address (default "0.0.0.0:6600")
--p2p.external-address string       P2P external address for peer advertising
```

Important:
- Open the JSON-RPC port (8484) and P2P port (6600) in your firewall.
- Ensure the P2P external address is reachable by other peers.

### Peer Configuration

```
--p2p.bootnodes string          Bootstrap nodes for initial network connection
--state-sync.enable             Use state sync (snapshots) instead of block sync
--state-sync.trusted-providers  List of the trusted snapshot providers in the node ID format
```

Recommendations:
- Set critical nodes as bootnodes for initial network connection. We recommend that you add our TN nodes as bootnodes.
  For example: `--p2p.bootnodes "1fb91e9aa09d0e4467e1c42883a7ea7e89aaf8dfe3ccec1990096e058907f7e9#ed25519@node-1.mainnet.truf.network:26656,66a720f322c30018bebc0ee4efa013a8e5982ea75cea27453eaad5cc8bfc5435#ed25519@node-2.mainnet.truf.network:26656"`
- Use the node list provided in `configs/network/v2/network-nodes.csv` as seeds for initial peer discovery
- Configure trusted providers for state sync using `--state-sync.trusted-providers`, together with `--state-sync.enable`: the trusted providers are only used when state sync is enabled. Currently, `node-1.mainnet.truf.network` is the canonical snapshot provider; other nodes do not generate snapshots. Example:
  `--state-sync.enable --state-sync.trusted-providers "1fb91e9aa09d0e4467e1c42883a7ea7e89aaf8dfe3ccec1990096e058907f7e9#ed25519@node-1.mainnet.truf.network:26656"`
- When specifying node IDs for peer connections, always use the full format: `<public key>#<key type>@<IP address>:<port>`

### Custom Database Configuration

If using a custom PostgreSQL setup, configure these parameters:

```
--db.host string   PostgreSQL host address (default "127.0.0.1")
--db.dbname string   Database name (default "kwild")
--db.pass string   Database password
--db.port string   Database port (default "5432")
--db.user string   Database user name (default "kwild")
```

## Additional Configuration

```
--db.read-timeout duration   Database read timeout (recommended: 60s, default: 45s)
```

We recommend a 60s timeout due to the potentially long execution time of deeply nested TN queries. The configuration file will be generated in the specified root directory.

For a complete list of options:
- Refer to the [Kwil documentation](https://docs.kwil.com)
- Run `kwild --help` or `kwild setup init --help`

After generating the configuration, you can manually edit the file for further customization.

## Generating the Configuration

Use `kwild` to generate your configuration file:

```bash
kwild setup init [flags]
```

Replace `[flags]` with the desired configuration options from this guide.

Remember to review and adjust these settings based on your specific requirements and infrastructure.

## Example Configuration

```bash
kwild setup init \
    --genesis ./configs/network/v2/genesis.json \
    --p2p.bootnodes "1fb91e9aa09d0e4467e1c42883a7ea7e89aaf8dfe3ccec1990096e058907f7e9#ed25519@node-1.mainnet.truf.network:26656,66a720f322c30018bebc0ee4efa013a8e5982ea75cea27453eaad5cc8bfc5435#ed25519@node-2.mainnet.truf.network:26656" \
    --state-sync.enable \
    --state-sync.trusted-providers "1fb91e9aa09d0e4467e1c42883a7ea7e89aaf8dfe3ccec1990096e058907f7e9#ed25519@node-1.mainnet.truf.network:26656" \
    --root ./tn-config
```

Note: In the example above, the bootnodes and the trusted provider are specified using the full node ID format (`<public key>#<key type>@<IP address>:<port>`). Keep the state sync flags on a new node: the v2 genesis file sets a `state_hash`, so a node that starts with an empty database and state sync off stops with `snapshot file not provided`.
