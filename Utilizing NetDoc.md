This document desicribes how to use NetDoc, step by step.

## Credentials

You are required to add credential used to access discoverables. Go to `NetDoc` -> `Credentials` and add a new credential:

* Name: the name of the group.
* Devices: all associated NetBox devices.

![Add device group](/files/netdoc-credential.png "Add credential")

## First discovery

Once at least one credential has been configured, the discovery can be started. Go to `Other` -> `Scripts` -> `NetDoc` -> `Add and discover` and configure your discovery parameters:

* Credential: select the credential to be used to access discoverables.
* Mode: select the mode (type) of the discoverables. Discovery is controlled by [mode](https://github.com/dainok/netdoc/tree/master/netdoc/discoverers "NetDoc discoverers").
* Site: select the site to be associated to discoverables.
* IP addresses: add the IP addresses to be added and discovered.
* Schedule at: set the date if you wanto to schedule or omit to run it immediatly.
* Recurs every: leave empty.
* Commit changes: false if you want a dry run.

![Add and discover script](/files/netdoc-script-adddiscoverable.png "Add and discover script")

Go to `Other` -> `Jobs` and monitor the job status:

* NetDoc.AddDiscoverable: shows the discovery phase, including login to discoverables, command executed. Once the job is completed, an ingest job is spawned.
* NetDoc.Ingest: shows the ingestion phase. In this phase outputs from discoverables are parsed, formatted and added to the NetBox database. Ingest jobs can spawn additional jobs of the same type.

The discovery and ingestion phases are controlled by the following parameters configured in the `configuration.py` file:

* `MAX_INGESTED_LOGS`: the number of ingested logs before spawning a new ingestion job (default is `50`).
* `NTC_TEMPLATES_DIR`: the path where NTC templates are installed (e.g. `/opt/ntc-templates/ntc_templates/templates`).
* `NORNIR_LOG`: where the `nornir.log` file is saved (default is NetBox directory, e.g. `/opt/netbox/netbox/nornir.log`).
* `NORNIR_TIMEOUT`: maximum seconds to be waited for each discovery (default is `300`).
* `NORNIR_SKIP_LIST`: a list of RegEx used to match the command to be skipped in the discovery phase (default is empty).
* `RAISE_ON_CDP_FAIL`: if an exception should be raised when managing CDP output (default is `True`).
* `RAISE_ON_LLDP_FAIL`: if an exception should be raised when managing LLDP output (default is `True`).

> CDP and LLDP details can differ. In some situation NetDoc could see more than one neighbor attached to a single wire. In this case, NetDoc by default will raise an exception. To skip the exceptiom set both `RAISE_ON_CDP_FAIL` and `RAISE_ON_LLDP_FAIL` to False.

Once the jobs are completed, check discoverable list:

* The three discoverable manually added shuold have a device attached, and should show some discovery logs.
* The devices discoverable via CDP and LLDP are showed with an IP address but require additional information to be discovered (see the Discoverable paragraph).

![Add and discover script](/files/netdoc-script-adddiscoverable.png "Add and discover script")

At this point the NetBox database should be populated. If not, please see the Discovery logs paragraph.

## Discovery logs

Once the ingestion phase is completed, all relevant data should be ingested in NetBox. Go to `NetDoc` -> `Logs` and monitor the log status:

* Configuration: stores running configuration. Logs are not supported nor ingested.
* Supported: only supported logs are parsed and ingested. Unsupported logs are useful to grab details from discoverables even if they are not ingested into NetBox.
* Success: command execution is considered to be failed when the output tringgers a RegEx defined in `FAILURE_OUTPUT`. Only success logs are parsed.
* Parsed: only success logs are parsed. Parsing uses different frameworks like NTC Templates. Parsing is controlled by the [parse method](https://github.com/dainok/netdoc/blob/master/netdoc/models.py#L355 "NetDoc models").
* Ingested: parsed logs are ingested to NetBox. Ingestion is controlled by [ingestion scripts](https://github.com/dainok/netdoc/tree/master/netdoc/ingestors "NetDoc ingestors").

![Discovery logs](/files/netdoc-discoverylogs-list.png "Discovery logs")

## Discoverable

Discoverables can be manually added or edited. Edit is required to discover devices found via CDP or LLDP. Go to `NetDoc` -> `Discoverables` and add or edit a discoverable:

* Address: the IP address or the FQDN to be used to reach the device.
* Credential: the credential to be used to login to the device.
* Mode: select the mode (type) of the discoverables. Discovery is controlled by [mode](https://github.com/dainok/netdoc/tree/master/netdoc/discoverers "NetDoc discoverers").
* Discoverable: True if the device should be discovered.
* Site: select the site to be associated to the device.

![Add Discoverable](/files/netdoc-discoverable.png "Add Discoverable")

## Manual discovery

Devices can be discovered using multiple methods.

Go to `NetDoc` -> `Discoverables` and select one or more discoverables and click the `Discover Selected` button.

![Discovery from discoverable list](/files/netdoc-discoverable-discover.png "Discovery from discoverable list")

Go to `NetDoc` -> `Discoverables`, open a discoverable and click the `Discover` button.

![Discovery from discoverable](/files/netdoc-discoverable-discover-single.png "Discovery from discoverable")

Go to `Other` -> `Scripts` -> `NetDoc` -> `Discovery`:

* Discoverables: choose one or more devices. If empty all devices will be selected for discovery.
* Undiscovered only: if flagged, only undiscovered devices will be selected for discovery.

![Discovery script](/files/netdoc-scripts-discovery.png "Discovery scripts")

> In any case, devices with `discoverable = False` will be skipped.

## Manual ingestion

Logs can be manually ingested or reingested. Go to `Other` -> `Scripts` -> `NetDoc` -> `Ingest` and start the script:

* Discoverables: choose one or more devices. If empty all devices will be selected for discovery.
* Re ingest: flag if you want to reingest all previously ingested logs.
* Max ingested logs: spit the job into multiple tasks.

![Ingest script](/files/netdoc-scripts-ingest.png "Ingest scripts")




