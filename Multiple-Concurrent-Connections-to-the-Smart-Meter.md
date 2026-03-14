Typically only one process can access a serial port at a time.
Even when you manage to open the serial port corresponding to the P1 cable from multiple processes, each process is likely to receive incomplete information.
This causes Homebridge P1 to log "invalid telegram", "crc error", or "no data received" warnings.

This might be an issue when you want multiple P1 clients, e.g. Homebridge P1 and another P1 reader/logger.
In this case, you need to relay the P1 telegrams from the P1 client connected to the serial port to the other P1 clients.

## Using `ser2net` as Relay
`ser2net` can be configured to allow multiple TCP connections to the serial port.
Homebridge P1 can use `ser2net` instead of using a direct connection to the serial port.
Set `serialPort` to the hostname and port of the `ser2net` connection, instead of to the `/dev/tty` file of the P1 cable.

I use the following configuration in `/etc/ser2net.yaml` for my DSMR 5.0 smart meter:
```
connection: &p1
    accepter: tcp,2000
    enable: on
    options:
      kickolduser: false
      max-connections: 3
      telnet-brk-on-sync: true
    connector: serialdev,/dev/ttyUSB0,115200n81,local
```
The `accepter` defines the network port where `ser2net` exposes this connection.  The `kickolduser` and `max-connections` options allow for up to 3 concurrent connections.  The `connector` setting defines the serial port device and serial protocol settings.  Make sure to use the correct device for the serial port.  For DSMR 2.2, use `9600e71` instead of `115200n81`.  Note that I removed the `banner` option.  If you don't, Homebridge P1 will issue a series of 'invalid telegram' warnings while trying to parse the banner.

To test the setup of `ser2net`, run `telnet localhost 2000`.  You should see the telegrams.

## Using Homebridge P1 as Relay
_Note: This feature will be removed in Homebridge P1 v2, see [Issue 83](https://github.com/ebaauw/homebridge-p1/issues/83)._

Homebridge P1 can relay telegrams over a web socket connection.
This is enabled through the `wsPort` setting in config.json.
When set, Homebridge P1 actually provides three paths on the web socket port:
- `telegram`, for the raw telegrams as strings;
- `rawData`, for the telegram converted 1:1 to JSON;
- `data`, for the parsed telegrams in JSON.

Homebridge P1 actually writes a debug message for each of these formats on startup.

Homebridge P1 can use the web socket provided by another Homebridge P1 instance instead of using a direct connection to the serial port.
I use this for testing Homebridge P1, as I only have one smart meter at home.
Set `host` in config.json, to specify the hostname and port of the web socket server.
The client Homebridge P1 uses the `data` path, so telegrams are parsed only once.

## Using Another P1 Client as Relay
Other P1 clients might relay the telegrams as well.
Unfortunately, there's no standard on how to do that.
Consequently, Homebridge P1 doesn't support connecting to another P1 client.

## Configuration

Connection | config.json | Relay to Other Homebridge P1 | Relay to Other P1 Clients
-- | -- | -- | --
Serial port | _(none for automatic discovery)_<br>`"serialPort": "/dev/ttyUSB0"` | Set `wsPort` and use a web socket<br>connection for the other instance. | n/a
`ser2net` | `"serialPort": "`_hostname_`:`_port_`"` | Set `wsPort` and use a web socket<br>connection for the other instance. | Configure `ser2net` to allow multiple connections<br>and configure other P1 client to use `ser2net`.
Web socket | `"host": "`_hostname_`:`_port_`"` | n/a | n/a