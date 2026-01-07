## Foundry

**Foundry is a blazing fast, portable and modular toolkit for Ethereum application development written in Rust.**

Foundry consists of:

- **Forge**: Ethereum testing framework (like Truffle, Hardhat and DappTools).
- **Cast**: Swiss army knife for interacting with EVM smart contracts, sending transactions and getting chain data.
- **Anvil**: Local Ethereum node, akin to Ganache, Hardhat Network.
- **Chisel**: Fast, utilitarian, and verbose solidity REPL.

## Documentation

https://book.getfoundry.sh/

## Usage

### Build

```shell
$ forge build
```

### Test

```shell
$ forge test
```

### Format

```shell
$ forge fmt
```

### Gas Snapshots

```shell
$ forge snapshot
```

### Anvil

```shell
$ anvil
```

### Deploy

```shell
$ forge script script/Counter.s.sol:CounterScript --rpc-url <your_rpc_url> --private-key <your_private_key>
```

### Cast

```shell
$ cast <subcommand>
```

### Help

```shell
$ forge --help
$ anvil --help
$ cast --help
```
# About 

 1. Create a basic AA on Ethereum
 2. Create a basic AA on ZkSync
 3. Deploy & send a userOp / transaction through them
    1. Not going to send an AA tx to Ethereum
    2. But we will send an AA tx to Zksync


In **Ethereum Setup** installed, **2** libraries

# Openzeppelin
```shell
$ forge install OpenZeppelin/openzeppelin-contracts
```

# Openzeppelin Account-Abstraction
```shell
$ forge install account-abstraction
```

For ZkSync Setup, the installed libraries are

# Foundry Era Contracts
```shell
$ forge install Cyfrin/foundry-era-contracts@v0.0.3
```