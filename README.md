# pfSense additional SNMP monitoring

A complementary Zabbix template that extends the official **PFSense by SNMP** template with operating-system monitoring. No Zabbix agent is required.

## Status and compatibility

Development version, exported in Zabbix 8.0 format. YAML structure and internal references have been checked locally; import and live collection have not yet been tested. The original template name and existing UUIDs are preserved for updates.

## Features

- RAM total, free, buffers, cache, estimated available memory and utilization.
- Swap total/free and percentage, with a zero-swap denominator guard.
- Logical CPU discovery, utilization per CPU, average utilization and load per CPU.
- Filesystem discovery, allocation units, total/used/free bytes and usage percentage.
- System name, description, host uptime, process count and user-session count.
- Kea DHCPv4/v6 process presence, with collection failures kept separate from missing processes.
- Configurable thresholds, warning/critical filesystem alerts, four graphs, filesystem graph prototypes and a system dashboard.

## Setup

1. Enable SNMP and the MibII, Host Resources and UCD modules on pfSense.
2. Configure the host SNMP interface and credentials in Zabbix. No credentials are stored in this repository.
3. Import `PFSense by SNMP Aditional.yaml` into Zabbix 8.0 using Update existing and Create new. Leave Delete missing unchecked. Review the import preview, especially the Kea items changing from SNMP to dependent items.
4. Link both the official template and this additional template to the host. Do not duplicate the memory keys through another template.
5. Review the template macros. Set `{$PFSENSE.KEA4.ENABLED}` to 0 where Kea DHCPv4 is not expected. DHCPv6 defaults to disabled: enable its item and set `{$PFSENSE.KEA6.ENABLED}` to 1 if required.
6. Run CPU and filesystem discovery, then wait for base items and calculated items to collect. Inspect unsupported items before enabling notification actions for the new triggers.

## Validation on the target host

RAM UCD OIDs and the storage table were observed on one pfSense VM in development. CPU, swap, system scalars, load averages and Kea processing still require end-to-end verification. Replace the example community and address below.

```sh
snmpwalk -v2c -c 'YOUR_COMMUNITY' -On PFSENSE_IP 1.3.6.1.2.1.25.3.3.1
snmpwalk -v2c -c 'YOUR_COMMUNITY' -On PFSENSE_IP 1.3.6.1.4.1.2021.4
snmpwalk -v2c -c 'YOUR_COMMUNITY' -On PFSENSE_IP 1.3.6.1.4.1.2021.10.1
snmpwalk -v2c -c 'YOUR_COMMUNITY' -On PFSENSE_IP 1.3.6.1.2.1.25.1
```

## Limitations

- Available RAM is estimated as free + buffers + cache; it does not guarantee the same accounting as the pfSense dashboard or ZFS ARC.
- Filesystem names use the full SNMP description. Discovery accepts descriptions starting with / and excludes /dev. Override the include/exclude macros to reduce duplicate or unwanted mounts.
- ZFS dataset capacities can overlap. Do not sum discovered filesystem capacities. Free space is size minus used, not a guarantee of space available to unprivileged processes after reservations.
- CPU averages/counts use discovered items with values. Before discovery/first collection they may be unsupported. CPU index changes can temporarily affect aggregates until lost resources expire.
- Host uptime TimeTicks wraps after about 497 days. A low-uptime event is not definitive evidence of reboot.
- Kea presence does not test DHCP responses. States 1/2/3 mean a loaded process; state 4 is invalid. Missing processes produce 0 only after a successfully parsed table.
- The Kea process walk is independent of the official template to keep import dependencies self-contained; it adds a second process-table walk.
- No disk latency, SMART, ZFS pool health, file integrity or Linux-specific CPU counters are provided.

## References

Design references: official Zabbix Linux, FreeBSD and pfSense templates. Their current master files use 8.2 format; this project adapts concepts for SNMP using 8.0 export fields rather than copying agent-specific collectors.

- https://github.com/zabbix/zabbix/blob/master/templates/os/linux/template_os_linux.yaml
- https://github.com/zabbix/zabbix/blob/master/templates/os/freebsd/template_os_freebsd.yaml
- https://github.com/zabbix/zabbix/blob/master/templates/app/pfsense_snmp/template_app_pfsense_snmp.yaml
