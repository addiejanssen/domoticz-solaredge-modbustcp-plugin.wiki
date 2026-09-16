# My SolarEdge Inverter only allows two connections

When developing a plugin to read data from an inverter, you may, at some point in time, want to run multiple clients that connect to the inverter.
However, my SolarEdge inverter supports only 2 simultaneous connections.

## Use a Modbus proxy!

The solution to the problem: use a Modbus proxy. The clients connect to the proxy and the proxy to the inverter.

I looked at several proxies and ended up using the [ModBus TCP proxy created by Tiago Coutinho](https://github.com/tiagocoutinho/modbus-proxy).

The proxy runs in a container based on the Docker file provided by Tiago.
The proxy is used by at least 2 Domoticz installations that run 24x7.
Next to that, I frequently start and stop another client while I am working on the plugin.
With this setup, the proxy fails when it is not restarted every 24 hours or so.
But next to that, it just does what it needs to do.
