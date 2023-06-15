In this page are reported the errors you can encouter while using NetDoc.

## NetDoc.Ingest status Errored

Ingestion can fail if an unknown situation is encountered by NetDoc. Go to Other -> Jobs and check if any `NetDoc.Ingest` has failed.

Example:

|-|-|-|
|32|Info|Ingesting log 255 with command show interfaces switchport on device 172.25.82.48 via netmiko_cisco_ios|
|33|Failure|An exception occurred: ValueError: Invalid interface mode ??? (10)|

In the above error the log `255` is failing because `???` is an invalid interface mode. Check this page for additional info.

## Nornir inventory is empty

~~~
Nornir inventory is empty
~~~

Your Nornir inventory does not contains Discoverable devices.

Go to `NetDoc` -> `Discoverables` and be sure the devices you want to ingest are configured with `discoverable = True`.

## Invalid interface mode

~~~
An exception occurred: ValueError: Invalid interface mode ??? (10)

Traceback (most recent call last):
  File "/Users/dainese/src/netbox/netbox/extras/scripts.py", line 476, in _run_script
    script.output = script.run(data=data, commit=commit)
  File "/Users/dainese/src/netbox/netbox/scripts/NetDoc.py", line 290, in run
    log_ingest(log)
  File "/Users/dainese/src/netdoc/netdoc/utils.py", line 373, in log_ingest
    module.ingest(log)
  File "/Users/dainese/src/netdoc/netdoc/ingestors/netmiko_cisco_ios_show_interfaces_switchport.py", line 19, in ingest
    mode = utils.normalize_interface_mode(item.get("mode"))
  File "/Users/dainese/src/netdoc/netdoc/utils.py", line 494, in normalize_interface_mode
    raise ValueError(f"Invalid interface mode {mode}")
ValueError: Invalid interface mode ??? (10)
~~~|

Interface mode is parsed by normalize_interface_mode(). Open an [issue on NetDoc](https://github.com/dainok/netdoc/issues "NetDoc issues") attaching the log.

## Multiple neighbors

~~~
An exception occurred: IntegrityError: Multiple neighbors on SWITCH5:GigabitEthernet0/3 (gi0/3) or VIOS4:GigabitEthernet0/0 (gi0/0)
~~~

According to CDP and LLDP information, a device is connected to multiple neigbhor. In some situation NetDoc could see more than one neighbor attached to a single wire. In this case, NetDoc by default will raise an exception. To skip the exceptiom set both `RAISE_ON_CDP_FAIL` and `RAISE_ON_LLDP_FAIL` to False. Or add CDP and/or LLDP commands to `NORNIR_SKIP_LIST`.

> CDP and LLDP details can differ. In some situation NetDoc could see more than one neighbor attached to a single wire. In this case, NetDoc by default will raise an exception. To skip the exceptiom set both `RAISE_ON_CDP_FAIL` and `RAISE_ON_LLDP_FAIL` to False.
