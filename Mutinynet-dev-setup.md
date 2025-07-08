# Mutinynet

Mutinynet is simply a Bitcoin Signet (Testnet) that is shared and used by a number of companies for development purposes.

You can set up a free Mutinynet node via Voltage if you do not have one already.

Our dev environment (http://api.dev.thebitcoincompany.com) exclusively uses Mutinynet Signet for both Bitcoin On-chain and Lightning Network.

<br>

## Resource links

* Faucet: https://faucet.mutinynet.com/
* Mempool Explorer: https://mutinynet.com/
* Wallet (examples): https://zeusln.com/  or  https://www.ridethelightning.info/

<br>

## Setup a dev wallet and node for testing

1. Connect an LN wallet (eg, Zeus Wallet or RTL) to your Mutinynet node (note that you can set up a free Mutinynet node via Voltage if you don't have one already).
2. Create a Lightning invoice on your Mutinynet wallet/node for an amount like 1-2m sats, then pay the invoice using the Mutinynet faucet: https://faucet.mutinynet.com (this will automatically set up a channel between your Mutinynet wallet node and the faucet node).
3. Pay our sandbox invoice or test our sandbox withdrawals*.
4. Optionally, you can set up channels between your Mutinynet node and ours (eg, our Clearnet node: 029fd9e50c7c3edfc439b6e4182ca2550c415139a2277be3fa52b6c1942984a15b@3.136.126.142:9735 and/or our Tor node: 0379742cb3ae9f356acc5617168162d36d237f0c1a55988defbb4444fde603cdb6@xhugcr7c6ijrlxebzjujyibhnbgf4hntjpkeni6ytonro2w7hkb6fcyd.onion:9735).

_* On-chain withdrawals: Currently, withdrawals from our dev server apps will only work via Lightning, as we have some static On-chain validations that prevent withdrawals outside of Mainnet. Additionally, our On-chain withdrawal queue is currently not active in our dev environment._


