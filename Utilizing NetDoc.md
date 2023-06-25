This chapter provides a comprehensive guide on how to utilize NetDoc step by step.

## Credentials

To access discoverable devices, it is necessary to add the appropriate credentials. Go to `NetDoc` -> `Credentials` and add a new credential:

* Name: the name of the credential.
* Username: The username (if required) used to log in to the device.
* Password: The password (if required) used to log in to the device.
* Enable password: The password (if required) to elevate privileges.

![Add credential](files/netdoc-credential.png "Add credential")

## First discovery

Once you have configured at least one credential, you can initiate the discovery process. Go to `Other` -> `Scripts` -> `NetDoc` -> `Add and discover` and configure your discovery parameters:

* Credential: select the credential to be used for accessing discoverable devices.
* Mode: select the mode (type) of the discoverables. The discovery process is controlled by the respective [modes](https://github.com/dainok/netdoc/tree/master/netdoc/discoverers "NetDoc discoverers").
* Site: select the site to be associated with the discoverables.
* IP addresses: add the IP addresses to be discovered.
* Schedule at: set the date if you want to schedule the discovery or leave it empty to run immediately.
* Recurs every: leave it empty.
* Commit changes: set it to `False` for a dry run.

![Add and discover script](files/netdoc-script-adddiscoverable.png "Add and discover script")

Go to `Other` -> `Jobs` and monitor the job status:

* `NetDoc.AddDiscoverable`: indicates the discovery phase, including device login and executed commands. Once this job is completed, an ingest job is initiated.
* `NetDoc.Ingest`: represents the ingestion phase. In this phase, the outputs from discoverable devices are parsed, formatted, and added to the NetBox database. Ingest jobs may spawn additional jobs of the same type.

The behavior of the discovery and ingestion phases is determined by the parameters configured in the `configuration.py` file:

* `MAX_INGESTED_LOGS`: specifies the number of ingested logs before initiating a new ingestion job (default is `50`).
* `NTC_TEMPLATES_DIR`: defines the path where NTC templates are installed (e.g., `/opt/ntc-templates/ntc_templates/templates`).
* `NORNIR_LOG`: specifies the location where the nornir.log file is saved (default is the NetBox directory, e.g., `/opt/netbox/netbox/nornir.log`).
* `NORNIR_TIMEOUT`: specifies the maximum time in seconds to wait for each discovery (default is `300`).
* `NORNIR_SKIP_LIST`: provides a list of regular expressions (RegEx) used to match the commands that should be skipped during the discovery phase (default is empty).
* `RAISE_ON_CDP_FAIL`: determines whether an exception should be raised when managing CDP output (default is `True`).
* `RAISE_ON_LLDP_FAIL`: determines whether an exception should be raised when managing LLDP output (default is `True`).

> CDP and LLDP details can vary. In some cases, NetDoc may detect multiple neighbors attached to a single wire. By default, NetDoc raises an exception in such cases. To bypass the exception, set both `RAISE_ON_CDP_FAIL` and `RAISE_ON_LLDP_FAIL` to `False`.

After the jobs are completed, check the discoverable list:

* The manually added discoverables should have devices attached and display some discovery logs.
* The devices discovered via CDP and LLDP will be shown with an IP address but require additional information to be fully discovered (see the Discoverable section).

![Add and discover script](files/netdoc-script-adddiscoverable.png "Add and discover script")

At this point, the NetBox database should be populated. If not, please refer to the Discovery logs section.

## Discovery logs

Once the ingestion phase is complete, all relevant data should be successfully ingested into NetBox. Go to `NetDoc` -> `Logs` and monitor the log status:

* Configuration: stores the running configuration. These logs are not supported or ingested.
* Supported: only supported logs are parsed and ingested. Unsupported logs can still provide details from discoverable devices, even if they are not ingested into NetBox.
* Success: command execution is considered failed when the output triggers a RegEx defined in `FAILURE_OUTPUT`. Only success logs are parsed.
* Parsed: only success logs are parsed using different frameworks like NTC Templates. Parsing is controlled by the respective [parse method](https://github.com/dainok/netdoc/blob/master/netdoc/models.py#L355 "NetDoc models").
* Ingested: parsed logs are ingested into NetBox. Ingestion is controlled by the [ingestion scripts](https://github.com/dainok/netdoc/tree/master/netdoc/ingestors "NetDoc ingestors").

![Discovery logs](files/netdoc-discoverylog-list.png "Discovery logs")

## Discoverable

Discoverables can be manually added or edited. Editing is required to discover devices found via CDP or LLDP. Go to `NetDoc` -> `Discoverables` and add or edit a discoverable:

* Address: the IP address or FQDN used to reach the device.
* Credential: the credential used to login to the device.
* Mode: select the mode (type) of the discoverable. The discovery process is controlled by the respective [mode](https://github.com/dainok/netdoc/tree/master/netdoc/discoverers "NetDoc discoverers").
* Discoverable: set it to True if the device should be discovered.
* Site: select the site to be associated with the device.

![Add Discoverable](files/netdoc-discoverable.png "Add Discoverable")

## Manual discovery

Devices can be discovered using various methods.

Go to `NetDoc` -> `Discoverables` and select one or more discoverables and click the `Discover Selected` button.

![Discovery from discoverable list](files/netdoc-discoverable-discover.png "Discovery from discoverable list")

Go to `NetDoc` -> `Discoverables`, open a discoverable and click the `Discover` button.

![Discovery from discoverable](files/netdoc-discoverable-discover-single.png "Discovery from discoverable")

Go to `Other` -> `Scripts` -> `NetDoc` -> `Discovery`:

* Discoverables: choose one or more devices in the discoverables field. If left empty, all devices will be selected for discovery..
* Undiscovered only: check the box if you want to select only undiscovered devices for discovery..

![Discovery script](files/netdoc-scripts-discovery.png "Discovery scripts")

> Devices with `discoverable = False` will be skipped during the discovery process.

## Manual ingestion

Logs can be manually ingested or re-ingested. Go to `Other` -> `Scripts` -> `NetDoc` -> `Ingest` and start the script:

* Discoverables: choose one or more devices. If left empty, all devices will be selected for ingestion.
* Re ingest: check this box if you want to re-ingest all previously ingested logs.
* Max ingested logs: divide the job into multiple tasks.

![Ingest script](files/netdoc-scripts-ingest.png "Ingest scripts")

[To Be Continued]

## Post discovery

Once the discovery and ingestion phases are terminated, you should review:

* Logs: in `NetDoc` -> `Logs`, check which supported logs has errors (`success = False`, `parsed = False`, `ingested = False`).
* Devices: in `Devices` -> `Devices`, review ingested devices and pay attetion to interfaces and IP addresses.
* Cables: in `Connections` -> `Cables`, review ingested cables.
* IP Addresses: in `IPAM` -> `IP ADDRESSES` -> `IP Addresses`, review ingested IP addresses.
* Prefixes: in `IPAM` -> `PREFIXES` -> `Prefixes`, review prefixes (for each IP addresses, the IP network should be ingested).
* VRFs: in `IPAM` -> `VRFS`-> `VRFs`, review ingested VRFs (check for missing and duplicated VRFs).
* VLANs: in `IPAM` -> `VLANS` -> `VLANs`, review ingested VLANs (check for missing and duplicated VLANs).

Remember that trunk configured to pass `1,1000-3000` VLANs will ingest 2001 VLANs even if they are not used. The reason is NetBox allows interface to be configured to trunk all VLANs, or to specify VLANs one by one.

## Fixing IP addresses VRF

VRF is an attribute local to the device. From a human perspective, VRFs are global. This can lead to ingestion errors:

* Local interface could be in the `default` VRF, but the network is associated and exported using a specific VRF.
* Local interface could be configured in the `VRFGREEN`, even if the correct name is `GREEN`.

After the discovery and ingestion phases, a network administrator should review IP addresses and Prefixes and fix VRFs.

Got to `IPAM` -> `PREFIXES` -> `Prefixes`, delete duplicates, and fix VRF:

![Prefixes](files/netbox-prefixes.png "Prefixes")

The above screenshot shows 4 duplicated VRFs that should be deleted.

Go to `IPAM` -> `IP ADDRESSES` -> `IP Addresses`, delete duplicates, and fix VRF:

![IP Addresses](files/netbox-ipaddresses.png "IP Addresses")

The above screenshot shows 2 IP addresses in the wrong VRF.

Changes will not be overwritten by NetDoc anymore.

Finally go to `Other` -> `Reports`, run `VRFIpPrefixIntegrityCheck` and check for errors:

![VRFIpPrefixIntegrityCheck report](files/netdoc-report-vrfipprefixintegritycheck.png "VRFIpPrefixIntegrityCheck report")

The above screenshot shows some IP addresses (global VRF) that don't belong to any Prefix. The reason is that IP addresses are in a specific VRF, not in the global.

## Network diagrams

Network diagrams can be plotted by NetDoc. Go to `NetDoc` -> `DIAGRAMS` -> `Diagrams` and add a new network diagram:

* Name: the name of the network diagram.
* Mode: select the mode of the network diagram. L2 to plot a layer 2 (cables) diagram, L3 to plot a network (routing) diagram.
* Device roles: limit the network diagram to one or more device roles. Leave empty do include everityhing.
* Sites: limit the network diagram to one or more sites. Leave empty to include eveything.
* Vrfs: limit the network diagram to one or more VRFs. Leave empty to include everything.
* Include global vrf: set and leaave the previous field empty to include global VRF only.

![Add diagram](files/netdoc-diagram.png "Add diagram")

Now go to `NetDoc` -> `DIAGRAMS` -> `Diagrams` and open the new diagram:

![Diagram](files/netdoc-diagram-example-1.png "Diagram")

Mind that:

* Node icons depends on device role; by default devices are created using a generic `Unknown` role.
* Node positions are random and dynamic. Use the `Static` button to select and fix positions, finally press `Save`.
* Press `Export` to download the diagram in [Draw.io](https://app.diagrams.net/ "Draw.io") format.

Icons are controlled by [DeviceImageChoices](https://github.com/dainok/netdoc/blob/master/netdoc/models.py#L27 "NetDoc models") (NetDoc diagram) and [DRAWIO_ROLE_MAP](https://github.com/dainok/netdoc/blob/master/netdoc/utils.py "NetDoc utils"). Icons used by NetDoc are a courtesy of [Netbox Topology Views Plugin](https://github.com/mattieserver/netbox-topology-views "Netbox Topology Views Plugin").

To automatically create all a required device roles, go to `Other` -> `Scripts` and run `Create device roles`. Then go to `Devices` -> `DEVICES` -> `Devices` and update the device role.

![Diagram](files/netdoc-diagram-example-2.png "Diagram")

## Maintenance jobs

Discover
Update IPAM from ARP tables
Purge


TO BE CONTINUED