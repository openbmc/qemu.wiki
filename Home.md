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
  * [proposal]( http://patchwork.ozlabs.org/patch/733401/) KONRAD Frederic

* MBOX

# Development

## Controllers

* Network FTGMAC100
 * basic support seems stable
 * fix u-boot support
 * check missing features before upstream

* SuperIO
  * required For OpenPOWER systems to access the flash. Will change in P9.

## Boards/Machines

# Upstream

## target for qemu-2.10
* ftgmac100 (sent but did not get review)
* smc: 
 * dummy bytes for fast read in user mode
 * DMA 

## target for qemu-2.9

* target-arm: Add VBAR support to ARM1176 CPUs. (done)
* romulus machine (done)
* smc: 
 * boot from flash image (done)
 * command mode (done)
 * dummy bytes for fast read in command mode (done)
* watchdog (done)
* tmp42{123} device model (sent)
* rx8900 RTC  (sent)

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
