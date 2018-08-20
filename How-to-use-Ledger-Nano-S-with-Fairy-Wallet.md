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

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/create-account-connect.png)

4. Create account window will appear. In order to create account you should get public key from the device. Click on key icon to get it. 

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/create-account-press-key.png)

5. The _Get Public Key_ window will appear. You will have to go though public key verification process. To do this press _Verify_.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/create-account-pk-verify.png)

6. Now you should match the key displayed on the device with the key displayed on the screen and press right button on the device to confirm.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/create-account-pk-ledger.png)

7. _COPY TO CLIPBOARD_ button will appear. Press it to get to next step.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/create-account-pk-copy.png)

8. This screen provide create account functionality directly from https://create-eos-account-for.me service developed by [Lecko(Taewoong La)](https://github.com/DiyLecko).

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/create-account-for-me.png)

Go though payment process. Enter your account name you want to create. _Owner's Public Key_ and _Active's Public Key_ should be populated by your key, retrieved from previous steps. Choose payment method and so on.

When account is created press _RETRY_ button at the bottom of the screen.

**NOTE**: This screen is not necessary. You can use any other existing services to create an account. The main requirement is to use public key retrieved from the device.

Here is the list of other available services:
* https://eostoolkit.io/account/create
* https://www.zeos.co
* https://eos-account-creator.com

9. Click on the account to enter into wallet.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/create-account-login.png)


## Send funds from a EOS Ledger account

1. Navigate to _TRANSFER FUNDS_ tab.

2. Enter the _Recipient_ EOS account you want to send funds to as well the _Amount_ (_Memo_ field is optional) and press _Confirm_.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/transfer-funds-fill-form.png)

3. Verify transaction information displayed on the screen with information displayed on the _Ledger_ device.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/transfer-funds-verify.png)

4. Press right hardware button on your device to sign the transaction. 

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/transfer-funds-success.png)

## Stake funds

1. Navigate to _STAKE_ tab.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/stake-fill-form.png)

_STAKE_ tab is divided on three parts: fill form, list of accounts whom resources are delegated to, and visual representation for delegated stakes colored per account.

2. Specify the stake recipient, new staked values for NET and CPU and press _Confirm_.

3. Verify transaction information displayed on the screen with information displayed on the _Ledger_ device.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/stake-verify.png)

4. Press right hardware button on your device to sign the transaction.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/stake-success.png)

## RAM Management

1. Navigate to _RAM_ tab.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/ram-management-fill-form.png)

_RAM_ tab is divided on three parts: buy RAM form, sell RAM form and visual representation of RAM usage.

You can buy RAM for other accounts as well.

2. Enter new amount of tokens that you want exchange to RAM, and press _Confirm_.

3. Verify transaction information displayed on the screen with information displayed on the _Ledger_ device.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/ram-management-verify.png)

4. Press right hardware button on your device to sign the transaction.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/ram-management-success.png)

## Vote

1. Navigate to _Vote_ tab.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/vote-select.png)

2. Select Block Producers whom you want to vote for and press _VOTE_. You can vote up to 30 Block Producers.

3. Verify transaction information displayed on the screen with information displayed on the _Ledger_ device.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/vote-verify.png)

4. Press right hardware button on your device to sign the transaction.

![](https://github.com/tarassh/fairy-wallet/blob/master/resources/application/vote-success.png)