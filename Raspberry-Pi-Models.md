| Pi                                                                                     | Year  | RAM      | Arch  | CPU                                                                 | WiFi                                                           |
| -------------------------------------------------------------------------------------- | ----- | -------- | ----  | ------------------------------------------------------------------- | -------------------------------------------------------------- |
| [1A/A+](https://www.raspberrypi.com/products/raspberry-pi-1-model-a-plus/)             | 2014  | 256/512M | ARMv6 | 1GHz single-core CPU                                                | -                                                              |
| [1B](https://www.raspberrypi.com/products/raspberry-pi-1-model-b/)                     | 2012  | 256/512M | ARMv6 | 1GHz single-core CPU                                                | -                                                              |
| [1B+](https://www.raspberrypi.com/products/raspberry-pi-1-model-b-plus/)               | 2014  | 512MB    | ARMv6 | 1GHz single-core CPU                                                | -                                                              |
| [2B](https://www.raspberrypi.com/products/raspberry-pi-2-model-b/)                     | 2015  | 1G       | ARMv7 | 900MHz quad-core ARM Cortex-A7 CPU                                  | -                                                              |
| [3A+](https://www.raspberrypi.com/products/raspberry-pi-3-model-a-plus/)               | 2018  | 512MB    | ARMv8 | Broadcom BCM2837B0, Cortex-A53 (ARMv8) 64-bit SoC @ 1.4GHz          | 2.4GHz and 5GHz IEEE 802.11.b/g/n/ac wireless LAN              |
| [3B](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/)                     | 2016  | 1G       | ARMv8 | Quad Core 1.2GHz Broadcom BCM2837 64bit CPU                         | BCM43438 wireless LAN                                          |
| [3B+](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/)               | 2018  | 1G       | ARMv8 | Broadcom BCM2837B0, Cortex-A53 (ARMv8) 64-bit SoC @ 1.4GHz          | 2.4GHz and 5GHz IEEE 802.11.b/g/n/ac wireless LAN              |
| [pi4-B](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/)   | 2019  | 1/2/4/8G | ARMv8 | Broadcom BCM2711, Quad core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz | 2.4 GHz and 5.0 GHz IEEE 802.11ac wireless                     |
| [pi400](https://www.raspberrypi.com/products/raspberry-pi-400/specifications/)         | 2020  | 4G       | ARMv8 | Broadcom BCM2711 quad-core Cortex-A72 (ARM v8) 64-bit SoC @ 1.8GHz  | Dual-band (2.4GHz and 5.0GHz) IEEE 802.11b/g/n/ac wireless LAN |
| [Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/)                        | 2021  | 264K     | ARMv6 | Dual-core Arm Cortex-M0+ processor, flexible clock up to 133 MHz    | -                                                              |
| [Pico W/WH](https://www.raspberrypi.com/products/raspberry-pi-pico/)                   | 2022  | 264K     | ARMv6 | Dual-core Arm Cortex-M0+ processor, flexible clock up to 133 MHz    | 2.4GHz 802.11n wireless LAN                                    |
| [Zero](https://www.raspberrypi.com/products/raspberry-pi-zero/)                        | 2015  | 512MB    | ARMv6 | 1GHz single-core CPU                                                | -                                                              |
| [Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/)                    | 2017  | 512MB    | ARMv6 | 1GHz, single-core CPU                                               | 802.11 b/g/n wireless LAN                                      |
| [Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)                | 2021  | 512MB    | ARMv8 | 1GHz quad-core 64-bit Arm Cortex-A53 CPU                            | 2.4GHz 802.11 b/g/n wireless LAN                               |

## In a nutshell

- `ARMv6`: Pi `Pico`, `Zero`, `1`
- `ARMv7`: Pi `2`
- `ARMv8`: >= `3`, `Zero 2W`
- WiFi: >= `3`
- WiFi `n`: `Pico`, `Zero W`, `Zero 2 W`, >= `3`
- WiFi `ac`: >= `3`
- *No RAM*: `Pico`
- `256M`: `1A`, `1B`
- `512M`: `1A+`, `1B/B+`, `3A+`, `Zero/W/WH`
- `1G`: `2B`, `3B`, `3B+`, `4B`
- `4G+`: `4B*`, `400`

## ⚠️ Important

- **Raspbian** `armhf` means `ARMv6 + VFPv2` while **Debian** `armhf` means `ARMv7`.
- [base-image](https://github.com/offspot/base-image) is pi-gen based and thus raspbian meaning its core packages are `armhf` (`armv6`, upward compatible)

## References

- https://en.wikipedia.org/wiki/Raspberry_Pi#Model_comparison
- https://eloydegen.com/blog/posts/arm-linux-distribtions/