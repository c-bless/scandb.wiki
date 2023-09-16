# Report Templates

Example report templates can be found under [examples/](https://bitbucket.org/cbless/scandb/src/master/examples/) in this repository.


## Database objects injected into a DOCX-template
The objects listed below are injected into the template. They are acccessible under
the following names:

| Template Variable | Description |
| ----------------- | ------- |
| *vulns* | Contains an unsorted list of vulnerabilities (objects of type *ReportVuln*) |
| *vulns_by_plugin* | Contains a list of vulnerabilities sorted by plugins (objects of type *ReportVulnPlugin*)|
| *vulns_by_host* | Contains a list of vulnerabilities sorted by Hosts (objects of type *ReportVulnAdressList*)|
| *scan_stats* | Information about the imported scans (objects of type *ReportScanStat*)|
| *vuln_stats* | The amount of vulnerabilities per severity and host (objects of type *ReportVulnStat*)|
| *port_stats* | The amount of open TCP and UDP ports per host (objects of type *ReportPortStat*)|
| *host_port_list* | List of open ports per host (objects of type *ReportHostPortStat*)|


###  ReportVuln
The *ReportVuln* object contains information from Nessus findings. It provides the following attributes.

| Attribute | Description |
|-----|------|
| address | ip address |
| description | Nessus plugin description |
| synopsis | Nessus synopsis field|
| port  | Port number for the associated finding |
| protocol | TCP / UDP |
| service | detected service (e.g. www, ftp )|
| solution | Nesssus plugin solution |
| severity | Severity rating of the vulnerability (4=critical, 3=High, 2=Medium, 1=Low, 0=Informational)|
| xref | unparsed xref ouput from lib-nessus (JSON), used for external references (CVE, OSVDB, BID, ...)|
| cve | String with comma separated list of CVE reference numbers |
| bid | String with comma separated list of Bugtraq ID (BID) references |
| info |  unparsed info ouput from lib-nessus (JSON) |
| plugin_id | Nessus plugin id |
| plugin_name | Nessus plugin name |
| plugin |unparsed plugin ouput from lib-nessus (JSON)|
| plugin_family | Nessus plugin plugin_family |
| plugin_output | Nessus plugin output |
| risk |unparsed risk from lib-nessus (JSON) |
| exploit_available |If a public exploit exists for the vulnerability |
| expoitablility_ease | Description of how easy it is to exploit the issue|
| canvas_name | The name of the CANVAS exploit package |
| metasploit_name | The name of the Metasploit exploit module|


###  ReportVulnPlugin
The *ReportVulnPlugin* object contains information from Nessus plugins. It has a subset
of fields of the ReportVulns class. Used for the *vulns_by_plugin* list when
generating the report. The following fields are missing compared to *ReportVulns*:
*plugin_output, address, port, protocol, service*. Instead of these files a list
of address objects is used that provide this information.
It provides the following attributes.

| Attribute | Description |
|-----|------|
| addresses | list affected systems (*ReportVulnAdress* objects)  |
| description | Nessus plugin description |
| synopsis | Nessus synopsis field|
| solution | Nesssus plugin solution |
| severity | Severity rating of the vulnerability (4=critical, 3=High, 2=Medium, 1=Low, 0=Informational)|
| xref | unparsed xref ouput from lib-nessus (JSON), used for external references (CVE, OSVDB, BID, ...)|
| cve | String with comma separated list of CVE reference numbers |
| bid | String with comma separated list of Bugtraq ID (BID) references |
| info |  unparsed info ouput from lib-nessus (JSON) |
| plugin_id | Nessus plugin id |
| plugin_name | Nessus plugin name |
| plugin |unparsed plugin ouput from lib-nessus (JSON)|
| plugin_family | Nessus plugin plugin_family |
| risk |unparsed risk from lib-nessus (JSON) |
| exploit_available |If a public exploit exists for the vulnerability |
| expoitablility_ease | Description of how easy it is to exploit the issue|
| canvas_name | The name of the CANVAS exploit package |
| metasploit_name | The name of the Metasploit exploit module|

###  ReportVulnAddress
The *ReportVulnAddress* object contains information for systems that are nested in the
*ReportVulnPlugin* object.

| Attribute | Description |
|-----|------|
| address | ip address |
| port  | Port number for the associated finding |
| protocol | TCP / UDP |
| service | detected service (e.g. www, ftp )|
| plugin_output | Nessus plugin output |

###  ReportVulnAddressList
The *ReportVulnByAddressList* object contains the ip address and a list of
*ReportVuln* objects.

| Attribute | Description |
|-----|------|
| address | ip address |
| vulns | list of vulnerabilities (ReportVuln objects)|


###  ReportVulnStat
The *ReportVulnStat* object contains the numbers of vulnerabilities per ip address.

| Attribute | Description |
|-----|------|
| address | ip address |
| critical | number of critical vulnerabilities|
| high | number of high vulnerabilities|
| medium | number of medium vulnerabilities|
| low | number of low vulnerabilities|
| info | number of infomative findings|


###  ReportPortStat
The *ReportPortStat* object contains the numbers of open TCP and UDP ports per ip address.

| Attribute | Description |
|-----|------|
| address | ip address |
| tcp |  number of open tcp ports |
| udp | number of open udp ports |

###  ReportHostPortStat
The *ReportHostPortStat* object provides a list of open ports per ip address.

| Attribute | Description |
|-----|------|
| address | ip address |
| ports |  comma separated list of ports |
| protocol | either 'tcp' or 'upd' |


###  ReportScanStat
The *ReportScanStat* object contains information about the imported scans.

| Attribute | Description |
|-----|------|
| id | ip address |
| start | start time (datetime)  |
| end |  end time (datetime) |
| elapsed |  duration of the scan (in seconds) |
| hosts_total | the number of hosts scanned |
| hosts_up | the number of hosts detected as ‘up’ during the scan  |
| hosts_down | the number of hosts detected as ‘down’ during the scan |
| name | Nmap parameters (cli commandline options) or Nessus Scan name |
