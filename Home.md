NetDoc is an automatic network documentation plugin for [NetBox](https://github.com/netbox-community/netbox "NetBox"). NetDoc aims to discover a partially known network populating netbox and drawing L2 and L3 diagrams.

NetDoc would be the industrialized, open-source tool available to the public to discover multi-vendor networks.

## Table of contents

1. [Introduction](/dainok/netdoc/wiki "Introduction")
1. [Device configuration](/dainok/netdoc/wiki/Device-configuration "Device configuration")
1. [NetBox with NetDoc installation](/dainok/netdoc/wiki/NetBox-with-NetDoc-installation "NetBox with NetDoc installation")
1. [Utilizing NetDoc](/dainok/netdoc/wiki/Utilizing-NetDoc "Utilizing NetDoc")
1. [Developing NetDoc](/dainok/netdoc/wiki/Developing-NetDoc "Developing NetDoc")
1. [Frequently Asked Questions and Errors](/dainok/netdoc/wiki/Developing-NetDoc "Frequently Asked Questions and Errors")

## Use Cases

* Unknown networks discovery.
* Continuous known networks discovery.
* Device discovery and MAC address tracking.
* Network diagram drawing

## Features

NetDoc is based on [NetBox](https://github.com/netbox-community/netbox "NetBox"), [Netmiko](https://github.com/ktbyers/netmiko "Netmiko"), [nornir](https://nornir.readthedocs.io/en/latest/ "nornir"), and [ntc-templates](https://github.com/networktocode/ntc-templates "ntc-templates").  The following NetBox features may be of interest in the context of FWAdmin:

* User roles.
* LDAP/Active Directory integration.
* API.

NetDoc features include:

* Discovers, via [nornir](https://nornir.readthedocs.io/en/latest/ "nornir") + [Netmiko](https://github.com/ktbyers/netmiko "Netmiko"), network devices fetching information (routing, adjacencies, configuration...).
* Populates [NetBox](https://github.com/netbox-community/netbox "NetBox") (devices, cables, IP addresses and prefixes).
* Creates network diagrams exportable in [Draw.io](https://app.diagrams.net/ "Draw.io") format.

The upcoming NetDoc releases will bring about significant changes to the way network engineers currently discover known and unknown networks. The objective is to help netowrk engineers to automatically build an IPAM database (based on [NetBox](https://github.com/netbox-community/netbox "NetBox"), and change how they manage and track network related informations.

## Supported devices

Currently, Cisco IOS, Cisco NXOS, Cisco XR, HPE Comware, and Linux devices are supported. Others can be added if they provide a CLI/API method to get device informations.

## How to Use NetDoc

To use NetDoc, you need:

* A set of supported network devices.
* A NetBox installation with the NetDoc plugin.
* Proper configuration of NetDoc.

The following chapters explain the steps mentioned above.

## Assumptions

Correlate data from different sources requires some assumptions:

* Device names are assumed unique and they are converted to uppercase.
* Interface labels are used to correlate interfaces from different sources/output (e.g. `show interfaces`, `show cdp neighbors`...). Labels are built from interface name or shortname using the `normalize_interface_label` function in `utils.py` file.
* Interface level VRFs have a local scope. Prefix and IP address level VRFs are used to globally track VRF. Because discovery scripts are not aware about global VRF, they set interface level VRF only. Discovery scripts do not modify IP address level VRF if IP address is already set. Users must manually update IP address and prefix level VRFs.
* NetBox don't have network objects. To draw L3 diagrams, NetDoc uses prefixes and IP addresses. Because there is no hard association between prefixes and IP addresses, mind that IP addresses are part of a specific prefix if they both have the same VRF.
* IP addresses of discoverable devices must be unique. They are used to correlate outputs and discoverables.
* A method to get the hostname of discoverable devices exists. This hostname is used to create NetBox devices associated to discoverables.
* Templates are used to parse hostnames and to select the right ingestor. If Netmiko can understand that `show ip arp` and `show ip arp vrf red` need the same template, ingestors must be aware of the specific VRF that can be found in the command line.
* L2 neighbors (LLDP/CDP) are used to guess L1 cabling. Interfaces with multiple netibhors raise an exception. NetDoc can be configured to skip that exception.

## Request for Help

If you require assistance, please [open an issue on GitHub](https://github.com/dainok/netdoc/issues "FWAdmin issues") and consider [sponsoring the project](https://github.com/sponsors/dainok "Become a sponsor to Andrea Dainese").
