# Mutinynet

Mutinynet is simply a BTC Signet (Testnet) that is shared and used by a number of companies for development purpose. One of those companies is Mutiny wallet which not just provides the network but also hosts a number of resources on top of that. Most importantly a fully working wallet and a faucet for test coins.

From now on our dev stage (http://api.dev.thebitcoincompany.com) is using the Mutiny Signet for the BTC and LND node.

## Resource links

* Wallet: https://signet-app.mutinywallet.com/
* Faucet: https://faucet.mutinynet.com/
* Mempool Explorer: https://mutinynet.com/

## Setup a dev wallet for testing

### Create wallet
When you open the signet wallet webpage above a fully working wallet is automatically created in the browser you are using (you can backup/restore if you want to use some other browser or move to a new device).

![image](https://github.com/The-Bitcoin-Company/api-docs/assets/440368/11dafeae-a2dd-4ea2-b88e-c1154eb6a178)

### Add liquidity
After creation the wallet is (obviously) empty but you can add liquidity via the faucet above with the following steps.

1. Click receive in the wallet
2. Enter sats amount you want to receive and continue
3. On the qr code screen click choose format and select either onchain address or LN invoice (depending on what kind of liquidity you require)
4. Click the qr code to copy the invoice or address
5. Open the faucet page https://faucet.mutinynet.com/

Now depending on the type of invoice you selected either paste into Bolt11 Payment Request and `Strike me now`: 
![image](https://github.com/The-Bitcoin-Company/api-docs/assets/440368/0179df29-ccbd-4b92-a240-a1fad6d09ff4)

Or in case of onChain funds paste the address into destination, select and amount and `Make it rain`:
![image](https://github.com/The-Bitcoin-Company/api-docs/assets/440368/adc35b82-8b74-40db-a24b-4d5f1ce0e982)

### Channels

I have already set up some in and outbound liquidity from our dev node to Mutiny lsp node so you should be set up for purchases and withdrawals from our dev environment. 

### On chain withdrawals

ATM withdrawals will only work via lightning as there are some static chain validations that prevent withdrawals outside of Mainnet. In addition to that the withdrawal queue is currently not active in dev.


