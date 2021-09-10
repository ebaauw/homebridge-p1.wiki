Typically only one process can access a serial port at a time.
Even when you manage to open the serial port corresponding to the P1 cable from multiple processes, each process is likely to receive incomplete information.
This causes Homebridge P1 to log "invalid telegram", "crc error", or "no data received" warnings.

This might be an issue when you want multiple P1 clients, e.g. Homebridge P1 and another P1 reader/logger.
In this case, you need to relay the P1 telegrams from the P1 client connected to the serial port to the other P1 clients.

## Using Homebridge P1 as relay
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

## Using another P1 client as relay
Other P1 clients might relay the telegrams as well.
Unfortunately, there's no standard on how to do that.
Consequently, Homebridge P1 doesn't support connecting to another P1 client.

