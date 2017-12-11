## Creating an ATM sign
To create an atm sign, place a sign with the first line: `[ATM]`. You can put whatever you want on the next lines, and you'll need the permission `tim.atm.place` to be able to do this.

![ATM Sign Layout](https://proxy.spigotmc.org/5c7abd1293b73990ca5e7dbf7a30c0bdab705b24?url=http%3A%2F%2Fi.imgur.com%2FuWTjYTc.jpg)

## Using an ATM sign
To use an atm sign, just click it. You'll need the permission `tim.atm.use` to be able to do this.

![An opened ATM](https://proxy.spigotmc.org/c32c12b6403e5d539213eb58e1cf1f2ac042a22f?url=https%3A%2F%2Fi.imgur.com%2FZWR6Kj1.gif)

## Configuring the ATM - Module
All labels, withdraw and deposit amounts can be configured using the section shown below in the config.yml.
You also have the opportunity to adjust the worth gradation of both deposit and withdraw in order to fit the economics on your server.
```
enable_atm: true
atm_title: "&cATM"
atm_withdraw: "&cWithdraw"
atm_deposit: "&cDeposit"
atm_balance: "&cBank balance:"
atm_worth_gradation:
  - 10.0
  - 100.0
  - 1000.0
  - 10000.0
```