## What is a Ledger Nano S?
A Ledger Nano S is a so called hardware wallet. A hardware wallet is a very secure and at the same time user friendly way to access your funds as the private key to your funds is stored on the hardware wallet device itself and doesn't get leaked. Your funds are safe even when connected to an infected or malicious computer or a phishing/scam web page.

The Ledger Nano S offers an official Fairy Wallet app.

## Before you start
Verify you have:

- A Ledger Nano S
- Windows 7+, macOS 10.8+ or Linux
- A USB port. Use an [adapter](https://www.ledgerwallet.com/products/ledger-otg-kit) for USB-C ports.
- Completed the [First Steps With Ledger Nano S](https://www.ledgerwallet.com/start/ledger-nano-s).
- Installed the [Ledger Live](https://www.ledgerwallet.com/live).

## Install the Fairy Wallet application

1. Launch the _Ledger Live_ and navigate to _Manager_ tab.
2. Connect and unlock your device using your PIN code.
3. Find _EOS_ in the list on the _APPLICATIONS_ tab.
4. Click on the green arrow button.
5. Press the checkmark button (should be the right one) on your device when asked: Allow _Ledger Manager_?
6. Verify that the application is correctly installed on your device by viewing its icon on the dashboard.

If the device displays Unable to install application check the solutions in this [article](https://support.ledgerwallet.com/hc/en-us/articles/115005171425-Unable-to-install-application).

TODO: add screen shot.

## Create an EOS Ledger Account

EOS unlike other blockchains has accounts. So, in order to perform any operations you need to have one. To create the account you need to retrieve _Public Key_ from the _Ledger_ device. To do that, please go though following steps:

1. Connect and unlock your device with your PIN code.
2. Open the _Fairy Wallet_ app.
3. Connect to EOS network entering one of the listed [endpoints](https://github.com/tarassh/fairy-wallet#connect-to-mainnet).

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/Connect.png)

4. Click on copy icon to the left from Public Key. 

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/CopyPublicKey1.png)

5. The key appeared on the screen should be identical to key displayed on the device.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/CopyPublicKey2.png)

6. Press right hardware button on your device if public keys are identical. _Copy to clipboard_ button will appear.

7. Press _Copy to clipboard_ button.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/CopyPublicKey3.png)

8. After you can paste your public key to any account creation service provided by the community.

**NOTE**: It is recommended to have more than 4KB of RAM on your account.

Here is the list of currently available services:
* https://eostoolkit.io/account/create
* https://www.zeos.co
* https://eos-account-creator.com

9. After successful account creation, please press _Retry_ button.

10. Select your account. 

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/ChooseAccount.png)

## Send funds from a EOS Ledger account

1. Navigate to _Send_ tab.

2. Enter the _Recipient_ EOS account you want to send funds to as well the _Amount_ (_Memo_ field is optional) and press _Confirm_.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/SendFunds.png)

3. Verify transaction information displayed on the screen with information displayed on the _Ledger_ device.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/ConfirmTx.png)

4. Press right hardware button on your device to sign the transaction. 

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/TxSuccessfull.png)

## Stake funds

1. Navigate to _System_ tab.

2. Enter new staked value and press _Confirm_.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/Stake.png)

3. Verify transaction information displayed on the screen with information displayed on the _Ledger_ device.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/ConfirmStake.png)

4. Press right hardware button on your device to sign the transaction.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/StakeSuccessfull.png)

## Buy RAM

1. Navigate to _System_ tab.

2. Enter new amount of tokens that you want exchange to RAM and press _Confirm_.
![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/BuyRam.png)

3. Verify transaction information displayed on the screen with information displayed on the _Ledger_ device.
![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/ConfirmBuyRam.png)

4. Press right hardware button on your device to sign the transaction.
![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/BuyRamSuccessfull.png)

## Vote

1. Navigate to _Vote_ tab.

2. Select Block Producers whom you want to vote for and press _Vote_. You can vote up to 30 Block Producers.
![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/Vote.png)

3. Verify transaction information displayed on the screen with information displayed on the _Ledger_ device.
![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/ConfirmVote.png)

4. Press right hardware button on your device to sign the transaction.
![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/VoteSuccessfull.png)