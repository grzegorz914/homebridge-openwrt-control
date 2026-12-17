# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Warning

- After update to v0.1.0 the plugin need to be reconfigured!

## [0.4.11] - (17.12.2026)

### Changes

- Node.js 22.12 or newer is required, Node.js 20 is no longer supported
- dependencies updated to the latest versions

## [0.4.10] - (16.12.2026)

### Changes

- fixed: a wireless section without a network name (SSID) is no longer shown

## [0.4.9] - (10.12.2026)

### Changes

- fixed: a saved file that is a symlink (for example moved to a RAM disk) was replaced by a normal file since the previous version, the file the link points to is now written and the link stays

## [0.4.8] - (10.12.2026)

### Changes

- fixed: a saved file (for example the list of inputs) could be damaged when two messages saved it at the same time, then the plugin could not start and logged a JSON parse error, the writes of one file are now queued and each one replaces the file only when it is complete

## [0.4.7] - (18.11.2026)

### Changes

- fixed: the RESTFul server tries again every 10 seconds when its port cannot be opened at the start of the plugin, a server that starts later is used by the running device
- fixed: MQTT does not queue the messages while the broker is not connected, the plugin stops to publish when the connection to the broker is lost and starts again after it is connected
- updated: dependencies, axios to the latest version

## [0.4.6] - (04.11.2026)

### Changes

- updated: dependencies, axios, express and mqtt to the latest versions

## [0.4.5] - (29.10.2026)

### Changes

- fixed: security, updated the locked versions of proxy-addr, follow-redirects and ip-address to fix the vulnerabilities reported by Dependabot

## [0.4.4] - (15.10.2026)

### Changes

- fixed: after a restart of the router the plugin could report `Access denied` for up to 4 minutes. A call that was refused twice in a row (the router was still starting) was remembered as denied by the ACL and the plugin did not log in again. Only optional calls (`iwinfo`) are remembered now, and only when the session was created for that call, a required call is read again on the next poll
- changed: what the ACL refused is forgotten after the session was renewed, so a changed ACL on the router is picked up without a restart of the plugin

## [0.4.3] - (15.10.2026)

### Changes

- fixed: Home Assistant discovery on current OpenWrt, `network.wireless status` is refused over HTTP with invalid argument, so channel, TX power and clients per SSID were always empty. The interfaces are now matched to the SSIDs with `iwinfo` by SSID and band, `network.wireless status` is still used first where it works
- fixed: after a router restart the cached session was unknown to the router and every call failed with `Access denied` until the session expired (up to 4 minutes), the plugin now logs in again once
- changed: the request timeout is 10 s (was 5 s) and a read is repeated once after a network error (timeout, reset, host unreachable), commands that change the router are never repeated
- changed: a call that the ACL of the user denies even with a fresh session is remembered, the plugin does not log in again on every poll for it

## [0.4.2] - (29.09.2026)

### Changes

- fixed: Home Assistant discovery, the config and the state are published again after a restart of the broker, a broker without persistence loses the retained messages

## [0.4.1] - (25.09.2026)

### Changes

- fix: Home Assistant radio entities had the same name on routers with two radios of one band (two `Wi-Fi 5 GHz`), radios are now named by band and radio number (`5 GHz Radio 0`, `Restart 5 GHz Radio 0`, `Channel 5 GHz Radio 0`), SSIDs get the radio added when the same network is on two radios of one band (`Dom 5 GHz Radio 2`). Entity ids do not change
- readme update

## [0.4.0] - (25.09.2026)

### Changes

- added: Home Assistant MQTT discovery (`HA Discovery` option in the MQTT section). The router appears as one device with native entities: switches for radios and SSIDs, WAN connectivity sensor, radio restart, reboot, network and Wi-Fi reload buttons, clients per SSID and total, channel and TX power per radio, WAN IP, firmware, last boot, load and memory usage
- added: optional Wi-Fi QR code image entity per access point SSID (`HA Wi-Fi QR Code` option), contains the Wi-Fi password
- added: MQTT and RESTful keys `Radio`, `RadioRestart` and `Ssid` with `{ "id": ..., "state": ... }`, the SSID is addressed by its UCI section
- added: MQTT availability topic (`<prefix>/Availability`, retained `online` / `offline` last will) when HA Discovery is enabled
- added: `iwinfo` read access in the ACL file, needed for clients, channel and TX power
- fix: a radio or SSID command sent during a poll was dropped, commands now wait for the running poll
- fix: the `Info` topic (MQTT and RESTful) and the wireless debug log contained the full UCI wireless config with the Wi-Fi passwords, secret options (`key`, passwords, RADIUS secrets) are now masked as `***`
- updated dependencies
- readme update

## [0.3.10] - (24.09.2026)

### Changes

- added: RESTFul request rate limit, 600 requests per minute per client and at most 1000 clients per minute, answered with `429` and `Retry-After`, one log warning per client and minute.

## [0.3.9] - (23.09.2026)

### Changes

- fix: MQTT client had `protocolVersion: 5` hardcoded, so brokers that only support MQTT 3.1.1 (e.g. the ioBroker MQTT adapter) accepted the TCP connection, failed the handshake, and got disconnected every second forever, with nothing published and no error logged. Added a `Protocol Version` option (5.0 / 3.1.1) in the MQTT section, and a one-time warning if no successful connection is established within 30 seconds
- readme update
- sample config update

## [0.3.8] - (23.09.2026)

### Added

- optional RESTful access `Token`. When set, every request (GET and POST) must send the header `Authorization: Bearer <token>`, otherwise the server responds `401`. Leaving it empty keeps the previous behaviour, so existing configs keep working
- readme update

## [0.3.7] - (13.09.2026)

### Changes

- bump dependencies

## [0.3.6] - (11.05.2026)

## Changes

- fix button commands not executing (wrong argument position in send call)
- fix external integration commands not executing (SystemReboot, NetworkReload, WirelessReload)
- fix radio status getCurrent searching wrong collection (wirelessSsids instead of wirelessRadios)
- fix SSID ConfiguredName onGet/onSet crash when SSID not found (missing null guard)
- fix logWarn never assigned in OpenWrt and Router classes
- fix logWarn not forwarded to RESTFul and MQTT integrations
- remove unused imports (AclPath, AclData, Functions) and dead code
- cleanup

## [0.3.2] - (18.02.2026)

## Changes

- MQTT refactor
- add funding
- bump deependencies
- readme updated
- cleanup

## [0.3.1] - (25.01.2026)

## Changes

- fix RESTFull and MQTT data present
- config schema updated
- readme updated
- cleanup

## [0.3.0] - (24.01.2026)

## Changes

- added ACL file to manually put in OpenWrt device
- added Fan as a additional control accessory type for Radio and SSID
- added possibility to change SSID name direct from Home app
- config schema updated
- readme updated
- cleanup

## [0.2.0] - (23.01.2026)

## Changes

- added link state monitoring
- added support radio restart instead of toggle on/off
- config schema updated
- readme updated
- cleanup

## [0.1.0] - (23.01.2026)

## Changes

- after update to v0.1.0 the plugin need to be reconfigured!
- added support to add radios dynamically without restart plugin
- added support to add ssids dynamically without restart plugin
- config validation improvements
- code refactor
- config schema update
- readme updated
- cleanup

## [0.0.9] - (20.01.2026)

## Changes

- readme update
- config schema update
- cleanup

## [0.0.8] - (20.01.2026)

## Changes

- readme update
- config schema update
- cleanup

## [0.0.7] - (20.01.2026)

## Changes

- readme update
- config schema update
- cleanup

## [0.0.6] - (19.01.2026)

## Changes

- config schema refactor and optimizations
- readme update
- cleanup

## [0.0.5] - (18.01.2026)

## Changes

- added name properties to config chema

## [0.0.4] - (18.01.2026)

## Changes

- added direct controll function over extra buttons
- added RESTFul and MQTT first functionality
- refactor and optimizations
- config schema updated
- readme updated
- cleanup

## [0.0.3] - (18.01.2026)

## Changes

- added support to use same ssids names on different radios
- fix ssid control
- refactor and optimizations
- cleanup

## [0.0.2] - (17.01.2026)

## Changes

- added RESTFul and MQTT external integration (work in progress)
- refactor and optimizations
- cleanup

## [0.0.1] - (16.01.2026)

## Changes

- initial release (WLAN control)
