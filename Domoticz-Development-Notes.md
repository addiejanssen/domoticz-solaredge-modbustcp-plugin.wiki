# Domoticz SolarEdge_ModbusTCP Development Notes

This article documents specifics that apply to the latest (**not yet released!**) SolarEdge ModbusTCP-**DEV** (v3.x.x) plugin.

The DEV and non DEV plugin can live next to each other. From a Domoticz point of view, these are 2 different plugins and will not interfere with each other.

## Current state

The v3.0.0 version of the plugin is a major rebuild of the v2.0.x version of the plugin.
As such, there will be bugs and this initial release does not yet have all the required functionality.

### Bugs

None identified at this moment.

### Missing functionality

The v3.0.0 version currently reads inverter information as specified by the SunSpec specifications.
SolarEdge implemented vendor specific measurements as documented in the "Power Control" specification.
The v2.0.x version of the plugin included this information as part of the inverter measurements, but the v3.0.0 does not. As a result, the following measurements are not yet available:
- RRCR State
- Active Power Limit
- cos-phi

Implementing "Power Control" specific functionality is the next step in the development roadmap.

## Installation of the plugin

The plugin can be downloaded as a zip-file from [releases](https://github.com/addiejanssen/domoticz-solaredge-modbustcp-plugin/releases).

Although the plugin can be installed by cloning the GitHub repository, this is not the recommended nor supported approach for the Domoticz SolarEdge_ModbusTCP plugin.

Once the zip-file is downloaded, go to the Domoticz `plugins` folder and create a new folder in there.
The name of the folder is not that important, since Domoticz will use the `plugin key` to identify the plugin.
Then unpack the contents of the zip-file in the folder.

The plugin may require additional libraries to run. These are documented in the `requirements.txt` file and can easily be installed using `pip3`.

The recommendation is to install the required libraries **in the plugin folder**. By doing so, it is possible to run different versions of the plugin next to each other that may require different versions of the same required library.

To do so, go to the folder where the plugin was installed and execute this command:
```
pip3 install -r requirements.txt -t .
```
Don't forget the **dot** at the end of that line. The `-t` is to install the dependencies in the supplied folder and the `.` is the current folder.

When this is the first time installation of the plugin, it is required to restart Domoticz to scan for the new plugin.

## Upgrading the plugin

The plugin can be upgraded without having to restart Domoticz.

To do so, first go to Domoticz and stop the plugin.

Then go to the folder where the plugin was installed and remove all files.
Then follow the installation instructions described above and make sure that you install the dependencies again in the folder where the plugin files were unzipped.

Once the files are all extracted, the plugin can be started again in Domoticz.

## Help/support

Any feedback or questions regarding the development version of the plugin can be discussed in the [Domoticz forum post](https://forum.domoticz.com/viewtopic.php?t=34039).

When posting questions or remarks, please make sure that it is clear **which version** of the plugin the topic is related to.

During testing new versions of the plugin may/will result in finding issues and bugs.
To fix issues, it is very important for the developers of the plugin to understand **what** went wrong.
Provide context when describing an issue and provide as much logging information and details as possible. The more the better.
