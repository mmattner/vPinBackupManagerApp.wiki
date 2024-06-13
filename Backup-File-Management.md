# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> Overview
Virtual Pinball Backup Manager (**VPBM**) backup files have a built in mechanism control where they can be used. This prevents unauthorised sharing of games as intended target host machine details must be known prior to games being backed up. This means that backups cannot be generated on one host machine and exported globally.

For many people, their virtual pinball environment contains a single pincab, however, other scenarios exist where people have multiple cabinets and download machines. One example of this would be a person with an existing cabinet, n the process of building a replacement cabinet.

**VPBM** addresses these scenarios by adding a mechanism by which up to two alternate hosts may be specified by **VPBM** on a host installation, once set, all game backups created from that point forward will be readable by instances of **VPBM** installed on the host, as well as on any host listed as an alternate host.

# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> Example Scenarios
Below are three example scenarios of how alternate hosts may be configured on a collection of three example host installs of **VPBM**. For each host **VPBM** install in these examples, an abstract version of the host configuration is provided showing which hosts have been allocated as alternate hosts. Information on how to configure alternate hosts is provided here.

## Scenario 1
In the first scenario, a master host (**HostA**) has been configured to share backups with two connected hosts (**HostB** and **HostC**) however backups created on **HostB** and **HostC** are only shared with the master host **HostA**.
<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/altHostsScenario1.jpg" width="661" />
## Scenario 2
In the second scenario, backups created on **HostC** is only shared with **HostA**, however any backups created on hosts **HostA** or **HostB** are shared with all three hosts.
<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/altHostsScenario2.jpg" width="661" />
## Scenario 3
In the final scenario, all three hosts have been configured to support sharing with the other two hosts in the example. This scenario is the cleanest scenario to use, and would support a setup where backups are stored on a central drive accessible to the three hosts, avoiding the need to transfer backups. Furthermore, this scenario would remove the cases where backups are shared to a host unable to process it.
<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/altHostsScenario3.jpg" width="661" />
# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> Incompatible Backup Checks
At selected times **VPBM** will perform checks of backup files to ensure that they are compatible with the current host. Some of these checks are triggered automatically while others are triggered by the user.<br/>
In most cases, when backup files are found to be incompatible, the user is given the option to delete them, or to shutdown to resolve. The exception to this is when the files found to be invalid are in a list of games being operated on in a bulk operation. in this case, the user is notified, and is able to take steps to address these issues post the bulk operation completing.

A high level summary of how checks are triggered is provided below.