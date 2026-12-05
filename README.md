# Stellar Hello World — VKU EC Sample

## Project Title

**Stellar Hello World — VKU EC Sample**

[GitHub repository](https://github.com/Thanhau1105/stellar-vku-hello-world)

## Project Description

An introductory Soroban smart contract based on the official Stellar Hello World sample. Its single function, `hello(to: String) -> Vec<String>`, returns `["Hello", to]`. For example, `hello("VKU")` returns `["Hello", "VKU"]`.

## Project Vision

Provide a small, reproducible starting point for learning to test, build, deploy, and invoke a Rust smart contract on Stellar Testnet.

## Key Features

- Returns a greeting for a supplied name.
- Includes the original Rust unit test in `contracts/hello-world/src/test.rs`.
- Supports calls through the Stellar CLI.
- Keeps contract behavior simple, with no persistent storage, authorization, or token operations.

## Usage Instructions

Run these commands from the repository root in PowerShell.

### 1. Check the development tools

The prepared environment uses Rust `1.100.1`, Stellar CLI `30.0.1`, and `soroban-sdk` `29.0.1`. Install the WebAssembly target for the active Rust toolchain if needed:

```powershell
rustc --version
stellar --version
rustup target add wasm32v1-none
```

### 2. Run the original test and build the contract

```powershell
cargo test
stellar contract build
```

The compiled contract is written to `target/wasm32v1-none/release/hello_world.wasm`.

### 3. Check the prepared Testnet identity

The prepared environment uses the local identity alias `student`. Check its public address:

```powershell
stellar keys address student
```

On a new machine, create and fund a Testnet identity if `student` is not already configured:

```powershell
stellar keys generate student --network testnet --fund
```

Reuse the existing identity on the prepared machine. Keep its secret key private.

### 4. Deploy to Testnet

```powershell
stellar contract deploy --wasm target/wasm32v1-none/release/hello_world.wasm --source-account student --network testnet --alias my-contract
```

Record the contract ID returned by the command. The deployed sample's ID is listed under Contract Detail below.

### 5. Invoke the deployed sample

```powershell
stellar contract invoke --id CBGB4WBIUZCRBPALCXRZL5RBIWEZYWSD23KKSGRBIGI6TMCACTTN3FW7 --source-account student --network testnet -- hello --to VKU
```

Expected result:

```json
["Hello", "VKU"]
```

This function is read-only. A successful simulation returns the greeting without requiring a state-changing transaction.

## Future Scope

- Add more greeting examples and input-focused tests.
- Build a small web interface that calls the contract.
- Extend the sample in a separate iteration to explore storage and authorization.

## Technology Stack

| Component | Version or role |
| --- | --- |
| Rust | 1.100.1 |
| Soroban SDK | 29.0.1 |
| Stellar CLI | 30.0.1 |
| WebAssembly target | `wasm32v1-none` |
| Stellar network | Testnet |

## Contract Detail

| Field | Value |
| --- | --- |
| Contract name | `hello-world` |
| Local contract alias | `my-contract` |
| Network | Stellar Testnet |
| Contract ID | `CBGB4WBIUZCRBPALCXRZL5RBIWEZYWSD23KKSGRBIGI6TMCACTTN3FW7` |
| Deployer public address | `GCCOUOSKM7RSL7O7JSYWI6KFYTGMOSFOJT6P3XFN33JN2RE7RFBGIKNE` |
| Public function | `hello(to: String) -> Vec<String>` |
| Example input | `"VKU"` |
| Example output | `["Hello", "VKU"]` |
| Contract source | `contracts/hello-world/src/lib.rs` |
| Original unit test | `contracts/hello-world/src/test.rs` |

[View the contract on Stellar Expert](https://stellar.expert/explorer/testnet/contract/CBGB4WBIUZCRBPALCXRZL5RBIWEZYWSD23KKSGRBIGI6TMCACTTN3FW7)

![Contract on Stellar Expert](image.png)

Testnet deployments and accounts can be removed by network resets. Redeploy and update these details when needed.

## Verification on the prepared machine

- Official sample build succeeded; optimized WASM size: 633 bytes.
- Original unit test: 1 passed, 0 failed.
- Testnet invocation returned ["Hello","VKU"].
- Deployment transaction: bb1c5bcc2e130015d1d874bf998fbf3e4f455faf5b8f2cea0928c0bf05df7b23.

