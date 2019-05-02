# node-shellies

## shellies

**`shellies.setAuthCredentials(username: string, password: string)`**

Set authentication credentials required to submit update request to shelly device. The same credentials will be used for all discovered devices.

## Device

#### methods

**`async getSettings()`**

**`async getStatus()`**

**`async reboot()`**

## Switch

_inherits from Device_

#### methods

**`async setRelay(index: number, value: boolean)`**

## Shelly1

_inherits from Switch_

#### props

**`relay0: boolean`**

## Shelly1PM

_inherits from Switch_

#### props

**`powerMeter0: number`**

**`relay0: boolean`**

## Shelly2

## Shelly4Pro

## ShellyHT

## ShellyPlug

## ShellySense
