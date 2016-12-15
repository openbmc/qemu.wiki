Welcome to the qemu wiki!

# TODO

* NCSI support
 * currently only a fake slirp [backend](https://github.com/openbmc/qemu/commit/aa3a881f2d3d55f0c2e738c35400eefe53cf275c).

* I2C 
 * OCC model 

* BT device  (part of the LPC Controller)
  * provide a backend for an external connection with the pnv platform.
  * host simulator ?

* GPIO Controller
 * should be useful for debug.
 * RX8900 INT line should be connected to GPIOJ0 for Witherspoon (This is needed if RTC alarms are used)

* VUART Controller 
  * over LPC 
  * use -chardev for external connection

* Clock infrastructure
  * Derive clock rates from strapping and SCU clock registers

# Development

## Controllers

* Static memory 
 * boot from flash. requires TCG modification to boot from a MMIO region. Complex.
 * command mode support to upstream
 * dma support to upstream
 * model option for the command line ? 

* Network FTGMAC100
 * basic support seems stable
 * fix u-boot support
 * check missing features before upstream

* I2C 
 * tmp42{123} device model
 * rx8900 RTC

* Watch dog
  * fixes required for linux reboot. done. 
  * to upstream

* SuperIO
  * required For OpenPOWER systems to access the flash. Will change in P9.

## Boards/Machines

* Romulus support
 * requires some change to configure a second CS. use HW strapping SCU70[WDT2]

## CPU

* target-arm: Add VBAR support to ARM1176 CPUs. See this [patch](https://github.com/legoater/qemu/commit/1af6e35fb9dcfea2295dcbcafd4ef1f55d90fdb2).

# Upstream

## target for qemu-2.9

* smc: DMA and command mode
* romulus
* watchdog
* ftgmac100 ? 

## qemu-2.8

* smc: segment registers support
* smc: ast2500 support. two spi controllers.
* ast2500 SoC
* ast2500 evaluation board
* SDMC controller

## qemu-2.7

* i2c controller
* scu controller
* smc controller

## qemu-2.6

* timer controller
* interrupt controller
* ast2400 SoC
* palmetto-bmc machine
