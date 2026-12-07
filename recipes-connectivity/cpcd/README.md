# cpcd

Recipe for the Silicon Labs [CPC daemon](https://github.com/SiliconLabs/cpc_daemon). It multiplexes the serial link to a Silicon Labs co-processor (RCP) so that several host stacks, for example zigbeed and otbr-agent, can share one radio.

## Packages

- `cpcd`: the daemon, `cpcd.service` and `/etc/cpcd.conf`
- `libcpcd`: the `libcpc` shared library

## Configuration

The installed `/etc/cpcd.conf` comes from the upstream project. It must be adapted to the board (serial or SPI device, baud rate, and so on), typically with a bbappend that replaces the file or a package that installs a replacement.

## Service

`cpcd.service` is installed but not enabled by default (`SYSTEMD_AUTO_ENABLE ?= "disable"`). Enable it from the image or a bbappend, for example `SYSTEMD_AUTO_ENABLE:${PN} = "enable"`, and order dependent services (zigbeed, otbr-agent) after it.

## PACKAGECONFIG

| Option | Default | Effect |
|---|---|---|
| `encryption` | on | Builds with `-DENABLE_ENCRYPTION=ON` and depends on `mbedtls` |
| `legacy-gpio-sysfs` | off | Uses the legacy sysfs GPIO interface |
