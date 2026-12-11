<div align="center">

# 🔵 Tellor Layer Mainnet Full Node & Validator Setup Guide

**A complete guide to running a Tellor Layer mainnet full node and registering as a validator**  
*System preparation, binary installation, state sync or genesis sync, and validator creation — step by step.*

[![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04+-E95420?style=flat-square&logo=ubuntu&logoColor=white)](https://ubuntu.com)
[![Tellor](https://img.shields.io/badge/Tellor-Mainnet-20A4F3?style=flat-square)](https://tellor.io)
[![Version](https://img.shields.io/badge/Node%20Version-v6.1.9-brightgreen?style=flat-square)](https://github.com/tellor-io/layer/releases)
[![Chain ID](https://img.shields.io/badge/Chain%20ID-tellor--1-blue?style=flat-square)](https://docs.tellor.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

[hazennetworksolutions.com](https://hazennetworksolutions.com)

</div>

---

> **Network:** Tellor Layer Mainnet (Chain ID: tellor-1)  
> **Version:** v6.1.9  
> **Planned Upgrade:** v6.2.0 at block 25,483,092 (proposal #30, voting ends 14 December 2026)  
> **Last Updated:** December 2026

---

## Table of Contents

- [Hardware Requirements](#hardware-requirements)
- [Network Endpoints](#network-endpoints)
- [Step 1 — System Verification](#step-1--system-verification)
- [Step 2 — System Update and Dependencies](#step-2--system-update-and-dependencies)
- [Step 3 — Install Go](#step-3--install-go)
- [Step 4 — Download Binary](#step-4--download-binary)
- [Step 5 — Install Cosmovisor](#step-5--install-cosmovisor)
- [Step 6 — Set Environment Variables](#step-6--set-environment-variables)
- [Step 7 — Initialize the Node](#step-7--initialize-the-node)
- [Step 8 — Download Genesis and Addrbook](#step-8--download-genesis-and-addrbook)
- [Step 9 — Configure Ports, Gas Prices and Pruning](#step-9--configure-ports-gas-prices-and-pruning)
- [Step 10 — Configure Seeds and Peers](#step-10--configure-seeds-and-peers)
- [Step 11 — Create Systemd Service](#step-11--create-systemd-service)
- [Step 12 — Sync the Node](#step-12--sync-the-node)
- [Step 13 — Start the Node](#step-13--start-the-node)
- [Step 14 — Create a Wallet](#step-14--create-a-wallet)
- [Step 15 — Register as a Validator](#step-15--register-as-a-validator)
- [Monitoring the Node](#monitoring-the-node)
- [Useful Commands](#useful-commands)
- [Staying Updated](#staying-updated)

---

## Hardware Requirements

| Component | Minimum | Recommended |
|---|---|---|
| Operating System | Ubuntu 22.04+ | Ubuntu 24.04 |
| CPU | 8 cores | 16 cores |
| RAM | 32 GB | 64 GB |
| Disk | 1 TB NVMe Gen4 | 2 TB NVMe Gen4 |
| Network | 500 Mbps down / 100 Mbps up | 1 Gbps |

> ⚠️ Tellor Layer is a high-performance oracle chain. Validators require higher specs than typical Cosmos chains.

---

## Network Endpoints

| Type | Endpoint |
|---|---|
| RPC | https://mainnet.tellorlayer.com/rpc/ |
| REST API | https://mainnet.tellorlayer.com/api/ |
| Explorer | https://layerscan.io |
| GitHub | https://github.com/tellor-io/layer |

---

## Step 1 — System Verification

After SSH-ing into your server, verify the system meets requirements:

```bash
lsb_release -a          # Should be Ubuntu 22.04 or higher
uname -r                # Kernel version
lscpu | grep -E "Model name|CPU\(s\)|Thread|Socket|Core"
free -h                 # Minimum 32 GB RAM
df -h                   # Minimum 1 TB free disk
```

---

## Step 2 — System Update and Dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git wget htop tmux build-essential jq make lz4 gcc unzip \
  screen btop iotop nethogs hdparm cmake perl automake autoconf libtool libssl-dev yq
```

---

## Step 3 — Install Go

Tellor Layer v6.1.9 requires **Go 1.24+**:

```bash
cd $HOME
VER="1.24.13"
wget "https://golang.org/dl/go$VER.linux-amd64.tar.gz"
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf "go$VER.linux-amd64.tar.gz"
rm "go$VER.linux-amd64.tar.gz"

echo "export PATH=\$PATH:/usr/local/go/bin:\$HOME/go/bin" >> $HOME/.bash_profile
source $HOME/.bash_profile
[ ! -d ~/go/bin ] && mkdir -p ~/go/bin
```

Verify the installation:

```bash
go version
```

Expected output: `go version go1.24.13 linux/amd64`

---

## Step 4 — Download Binary

```bash
mkdir -p $HOME/.layer/cosmovisor/genesis/bin

cd /tmp
wget https://github.com/tellor-io/layer/releases/download/v6.1.9/layer_Linux_x86_64.tar.gz
tar -xvzf layer_Linux_x86_64.tar.gz

mv layerd $HOME/.layer/cosmovisor/genesis/bin/
chmod +x $HOME/.layer/cosmovisor/genesis/bin/layerd
rm -f /tmp/layer_Linux_x86_64.tar.gz

ln -s $HOME/.layer/cosmovisor/genesis $HOME/.layer/cosmovisor/current -f
sudo ln -s $HOME/.layer/cosmovisor/current/bin/layerd /usr/local/bin/layerd -f
```

Verify:

```bash
layerd version
```

Expected output: `6.1.9`

---

## Step 5 — Install Cosmovisor

```bash
go install cosmossdk.io/tools/cosmovisor/cmd/cosmovisor@v1.6.0
```

Verify:

```bash
cosmovisor version
```

---

## Step 6 — Set Environment Variables

Tellor Layer requires a Token Bridge contract address. Add it to your shell profile:

```bash
MONIKER="YOUR_MONIKER"
PORT="26"   # Default is 26. Change to avoid conflicts (e.g. 27, 28...)

echo "export MONIKER=$MONIKER" >> $HOME/.bash_profile
echo "export LAYER_CHAIN_ID=\"tellor-1\"" >> $HOME/.bash_profile
echo "export LAYER_PORT=$PORT" >> $HOME/.bash_profile
echo "export TOKEN_BRIDGE_V2_ADDRESS=\"0x6ec401744008f4B018Ed9A36f76e6629799Ee50E\"" >> $HOME/.bash_profile
source $HOME/.bash_profile
```

---

## Step 7 — Initialize the Node

```bash
layerd config node tcp://localhost:${LAYER_PORT}657
layerd config keyring-backend test
layerd config chain-id tellor-1

layerd init $MONIKER --chain-id tellor-1
```

---

## Step 8 — Download Genesis and Addrbook

```bash
wget -O $HOME/.layer/config/genesis.json \
  https://raw.githubusercontent.com/hazennetworksolutions/tellor-mainnet/refs/heads/main/genesis.json

wget -O $HOME/.layer/config/addrbook.json \
  https://raw.githubusercontent.com/hazennetworksolutions/tellor-mainnet/refs/heads/main/addrbook.json
```

Verify genesis checksum:

```bash
sha256sum $HOME/.layer/config/genesis.json
```

---

## Step 9 — Configure Ports, Gas Prices and Pruning

### Custom Ports

```bash
sed -i.bak -e "s%:1317%:${LAYER_PORT}317%g;
s%:8080%:${LAYER_PORT}080%g;
s%:9090%:${LAYER_PORT}090%g;
s%:9091%:${LAYER_PORT}091%g;
s%:8545%:${LAYER_PORT}545%g;
s%:8546%:${LAYER_PORT}546%g" $HOME/.layer/config/app.toml

sed -i.bak -e "s%:26658%:${LAYER_PORT}658%g;
s%:26657%:${LAYER_PORT}657%g;
s%:6060%:${LAYER_PORT}060%g;
s%:26656%:${LAYER_PORT}656%g;
s%^external_address = \"\"%external_address = \"$(wget -qO- eth0.me):${LAYER_PORT}656\"%;
s%:26660%:${LAYER_PORT}660%g" $HOME/.layer/config/config.toml
```

### Gas Prices

```bash
sed -i 's|minimum-gas-prices =.*|minimum-gas-prices = "0loya"|g' \
  $HOME/.layer/config/app.toml
```

### Enable API

```bash
sed -i 's|address = "tcp://localhost:1317"|address = "tcp://0.0.0.0:1317"|g' \
  $HOME/.layer/config/app.toml
```

### CORS (required for API access)

```bash
sed -i 's|cors_allowed_origins = \[\]|cors_allowed_origins = ["*"]|g' \
  $HOME/.layer/config/config.toml
```

### Pruning

```bash
sed -i -e "s/^pruning *=.*/pruning = \"custom\"/" $HOME/.layer/config/app.toml
sed -i -e "s/^pruning-keep-recent *=.*/pruning-keep-recent = \"100\"/" $HOME/.layer/config/app.toml
sed -i -e "s/^pruning-interval *=.*/pruning-interval = \"19\"/" $HOME/.layer/config/app.toml
```

### Enable Prometheus (optional)

```bash
sed -i -e "s/prometheus = false/prometheus = true/" $HOME/.layer/config/config.toml
```

### Disable Indexer (saves disk space)

```bash
sed -i -e "s/^indexer *=.*/indexer = \"null\"/" $HOME/.layer/config/config.toml
```

---

## Step 10 — Configure Seeds and Peers

```bash
SEEDS="327fb4151de9f78f29ff10714085e347a4e3c836@rpc.tellor.nodestake.org:666"
PEERS="3037a8c239cdcdcf7fbc0ed050a11ecdc0397374@91.99.194.56:26656,17355981bc61dc3c4169158e3d73f22099a5f9c0@152.53.254.219:41767,5ef1ed1fec8700bf9ee16625db2718997ceb499d@157.180.52.245:41656,23a9da592ee6688eac45c82a256ef302a661469b@195.3.223.78:51656,95e55a6cfb850db8c23e969ddd461eac28b98702@3.91.103.4:26656,7fd4d34f3b19c41218027d3b91c90d073ab2ba66@54.221.149.61:26656,2737f23b2223ab1673ce682afdf50d34633f5f7c@69.250.123.126:26656,9358c72aa8be31ce151ef591e6ecf08d25812993@18.143.181.83:26656,2904aa32501548e127d3198c8f5181fb4d67bbe6@18.116.23.104:26656,5a9db46eceb055c9238833aa54e15a2a32a09c9a@54.67.36.145:26656,f2644778a8a2ca3b55ec65f1b7799d32d4a7098e@54.149.160.93:26656"

sed -i -e "/^\[p2p\]/,/^\[/{s/^[[:space:]]*seeds *=.*/seeds = \"$SEEDS\"/}" \
       -e "/^\[p2p\]/,/^\[/{s/^[[:space:]]*persistent_peers *=.*/persistent_peers = \"$PEERS\"/}" \
       $HOME/.layer/config/config.toml
```

---

## Step 11 — Create Systemd Service

> ⚠️ The service requires a wallet key name. Make sure to create your wallet first (Step 14) and replace `wallet` with the actual name you use.

```bash
sudo tee /etc/systemd/system/layerd.service > /dev/null << EOF
[Unit]
Description=Tellor Layer Node Service
After=network-online.target

[Service]
User=$USER
ExecStart=$(which cosmovisor) run start --home $HOME/.layer --keyring-backend test --key-name wallet --api.enable --api.swagger
Restart=on-failure
RestartSec=10
LimitNOFILE=65535
Environment="DAEMON_HOME=$HOME/.layer"
Environment="DAEMON_NAME=layerd"
Environment="UNSAFE_SKIP_BACKUP=true"
Environment="TOKEN_BRIDGE_V2_ADDRESS=0x6ec401744008f4B018Ed9A36f76e6629799Ee50E"
Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:$HOME/.layer/cosmovisor/current/bin"

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable layerd
```

---

## Step 12 — Sync the Node

There are two sync methods. **State sync is recommended** for a fast setup.

### Option A — State Sync (Recommended)

Get the trusted height and hash from the official RPC:

```bash
export LATEST_HEIGHT=$(curl -s https://mainnet.tellorlayer.com/rpc/block | jq -r .result.block.header.height)
export TRUSTED_HEIGHT=$((LATEST_HEIGHT - 35000))
export TRUSTED_HASH=$(curl -s "https://mainnet.tellorlayer.com/rpc/block?height=$TRUSTED_HEIGHT" | jq -r .result.block_id.hash)
echo "Trusted Height: $TRUSTED_HEIGHT"
echo "Trusted Hash:   $TRUSTED_HASH"
```

Apply the state sync config:

```bash
sed -i -E \
  -e "s|^enable *=.*|enable = true|" \
  -e "s|^rpc_servers *=.*|rpc_servers = \"https://mainnet.tellorlayer.com/rpc/,https://mainnet.tellorlayer.com/rpc/\"|" \
  -e "s|^trust_height *=.*|trust_height = $TRUSTED_HEIGHT|" \
  -e "s|^trust_hash *=.*|trust_hash = \"$TRUSTED_HASH\"|" \
  -e "s|^trust_period *=.*|trust_period = \"168h0m0s\"|" \
  $HOME/.layer/config/config.toml
```

### Option B — Genesis Sync

Genesis sync requires switching the binary at each upgrade height. This is managed automatically by Cosmovisor if upgrade binaries are placed in the correct directories.

| Upgrade | Block Height | Version |
|---|---|---|
| v5.0.0 | 1,534,900 | v5.0.0 |
| v5.1.0 | 3,891,401 | v5.1.0 |
| v5.1.1 | 6,699,035 | v5.1.1 |
| v5.1.2 | 8,593,590 | v5.1.2 |
| v6.0.0 | 9,908,000 | v6.0.0 |
| v6.1.0 | 13,280,690 | v6.1.0-fix |
| v6.1.1 | 13,590,000 | v6.1.1 |
| v6.1.3 | 15,017,000 | v6.1.3 |
| v6.1.4 | 16,958,500 | v6.1.4 |
| v6.1.5 | 17,003,500 | v6.1.5 |
| v6.1.6 | 20,829,833 | v6.1.6 |
| v6.1.7 | 22,003,500 | v6.1.7 |
| v6.1.8 | 22,460,000 | v6.1.8 |
| v6.1.9 | 24,412,000 | v6.1.9 |
| v6.2.0 | 25,483,092 (planned, proposal #30) | v6.2.0 |

> ⚠️ Genesis sync takes a very long time. State sync is strongly recommended for new setups.

---

## Step 13 — Start the Node

```bash
sudo systemctl start layerd
sudo journalctl -u layerd -f --no-pager -o cat
```

Verify the service is running:

```bash
sudo systemctl status layerd --no-pager
```

The service should show `active (running)`.

Check sync status:

```bash
layerd status 2>&1 | jq .SyncInfo
```

Wait until `catching_up` is `false` before proceeding to validator registration.

---

## Step 14 — Create a Wallet

```bash
layerd keys add wallet --keyring-backend test
```

> ⚠️ **CRITICAL:** Save your mnemonic phrase in a secure location. Without it, you cannot recover your wallet.

To recover an existing wallet:

```bash
layerd keys add wallet --recover --keyring-backend test
```

Check your balance:

```bash
layerd query bank balances $(layerd keys show wallet -a --keyring-backend test)
```

> ℹ️ **Note:** If you updated the service file with a different wallet name in Step 11, restart the service after creating your wallet:
> ```bash
> sudo systemctl restart layerd
> ```

---

## Step 15 — Register as a Validator

> The node must be **fully synced** and you must have **TRB tokens** before creating a validator.

### Get your pubkey:

```bash
layerd comet show-validator
```

### Create validator JSON:

```bash
cat > $HOME/validator.json << EOF
{
  "pubkey": $(layerd comet show-validator),
  "amount": "1000000loya",
  "moniker": "YOUR_MONIKER",
  "identity": "",
  "website": "",
  "security": "",
  "details": "",
  "commission-rate": "0.05",
  "commission-max-rate": "0.20",
  "commission-max-change-rate": "0.01",
  "min-self-delegation": "1"
}
EOF
```

### Submit the transaction:

```bash
layerd tx staking create-validator $HOME/validator.json \
  --from wallet \
  --chain-id tellor-1 \
  --keyring-backend test \
  --gas auto \
  --gas-adjustment 1.4 \
  --fees 500loya \
  -y
```

### Verify your validator:

```bash
layerd query staking validator \
  $(layerd keys show wallet --bech val -a --keyring-backend test)
```

---

## Monitoring the Node

### Watch live block commits:

```bash
sudo journalctl -u layerd -f --no-pager | grep "committed block"
```

### Full logs:

```bash
sudo journalctl -u layerd -f --no-pager
```

### Sync status:

```bash
layerd status 2>&1 | jq .SyncInfo
```

### Service management:

```bash
# Restart service
sudo systemctl restart layerd

# Stop service
sudo systemctl stop layerd

# Check status
sudo systemctl status layerd
```

---

## Useful Commands

### Wallet

```bash
# List wallets
layerd keys list --keyring-backend test

# Show wallet address
layerd keys show wallet -a --keyring-backend test

# Check balance
layerd query bank balances $(layerd keys show wallet -a --keyring-backend test)
```

### Staking

```bash
# Delegate tokens
layerd tx staking delegate \
  $(layerd keys show wallet --bech val -a --keyring-backend test) 1000000loya \
  --from wallet --chain-id tellor-1 --keyring-backend test \
  --gas auto --gas-adjustment 1.4 --fees 500loya -y

# Redelegate tokens
layerd tx staking redelegate \
  $(layerd keys show wallet --bech val -a --keyring-backend test) <NEW_VALOPER> 1000000loya \
  --from wallet --chain-id tellor-1 --keyring-backend test \
  --gas auto --gas-adjustment 1.4 --fees 500loya -y

# Undelegate tokens
layerd tx staking unbond \
  $(layerd keys show wallet --bech val -a --keyring-backend test) 1000000loya \
  --from wallet --chain-id tellor-1 --keyring-backend test \
  --gas auto --gas-adjustment 1.4 --fees 500loya -y
```

### Rewards

```bash
# Withdraw all rewards
layerd tx distribution withdraw-all-rewards \
  --from wallet --chain-id tellor-1 --keyring-backend test \
  --gas auto --gas-adjustment 1.4 --fees 500loya -y

# Withdraw commission
layerd tx distribution withdraw-rewards \
  $(layerd keys show wallet --bech val -a --keyring-backend test) --commission \
  --from wallet --chain-id tellor-1 --keyring-backend test \
  --gas auto --gas-adjustment 1.4 --fees 500loya -y
```

### Governance

```bash
# List proposals
layerd query gov proposals

# Vote on a proposal
layerd tx gov vote 1 yes \
  --from wallet --chain-id tellor-1 --keyring-backend test \
  --gas auto --gas-adjustment 1.4 --fees 500loya -y
```

### Validator Operations

```bash
# Edit validator
layerd tx staking edit-validator \
  --new-moniker "NEW_MONIKER" \
  --identity "" \
  --from wallet --chain-id tellor-1 --keyring-backend test \
  --gas auto --gas-adjustment 1.4 --fees 500loya -y

# Unjail validator
layerd tx slashing unjail \
  --from wallet --chain-id tellor-1 --keyring-backend test \
  --gas auto --gas-adjustment 1.4 --fees 500loya -y

# Check validator signing info
layerd query slashing signing-info $(layerd comet show-validator)
```

---

## Staying Updated

Follow these channels to stay informed about upgrades and announcements:

- Discord: [Tellor Discord](https://discord.gg/tellor)
- GitHub Releases: [tellor-io/layer Releases](https://github.com/tellor-io/layer/releases)
- Official Docs: [docs.tellor.io](https://docs.tellor.io/tellor/running-tellor/node-setup)

### Upgrade with Cosmovisor (example: v6.2.0)

The upgrade folder name must match the plan name in the governance proposal (`layerd query upgrade plan`).

```bash
mkdir -p $HOME/.layer/cosmovisor/upgrades/v6.2.0/bin

cd /tmp
wget https://github.com/tellor-io/layer/releases/download/v6.2.0/layer_Linux_x86_64.tar.gz
wget https://github.com/tellor-io/layer/releases/download/v6.2.0/layer_6.2.0_checksums.txt
sha256sum -c --ignore-missing layer_6.2.0_checksums.txt
tar -xvzf layer_Linux_x86_64.tar.gz

mv layerd $HOME/.layer/cosmovisor/upgrades/v6.2.0/bin/
chmod +x $HOME/.layer/cosmovisor/upgrades/v6.2.0/bin/layerd
rm -f /tmp/layer_Linux_x86_64.tar.gz /tmp/layer_6.2.0_checksums.txt
$HOME/.layer/cosmovisor/upgrades/v6.2.0/bin/layerd version
```

`sha256sum` must print `layer_Linux_x86_64.tar.gz: OK` and the version must be `6.2.0`. If the checksum fails, do not use the binary.

Cosmovisor will automatically switch to the new binary at the upgrade block height.

---

*Guide maintained by [HazenNetworkSolutions](https://hazennetworksolutions.com)*
