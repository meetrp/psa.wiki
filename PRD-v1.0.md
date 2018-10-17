## Details
| Version | v0.1 |
| --- | ---- |
| Date | 14-oct |
| Product Owners | [Rp](https://github.com/meetrp) |
| Reviewers | |

***

## Purpose and Scope
### Business Purpose
Packet sniffer and analyser (PSA) can intercept the packets on the network, store them and analyse them to achieve the following:
* detect network intrusion attempts
* monitoring WAN bandwidth
* detect exploited systems
* identify application level protocols (like GIT, Skype, etc…)

### Technical Purpose
* PSA is a stand-alone application that is meant to run on Linux systems.
* PFA can be run either in the background or in the foreground.
* PSA is expected to locally installed and run when necessary.
* PSA, once started, can run forever until stopped manually.

### Target Audience
PSA can be used by individuals who host Linux based servers, to understand the threat vector & eventually use the data to plug the loopholes in their network security.

***

## Assumptions and Dependencies
### Product Assumptions
* PSA will be monitored by the client & no self monitoring.
* PSA will be configured according to the constraints of the system on which this will be executed.

### Dependencies
* PSA will be run with the ‘root’ privileges.

***

## Features and Requirements
| \# | Requirement Type | Title | User Story | Importance | Notes | GitHub Issue \# |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Functional | Support multiple network interfaces | As a user<br>I want to support multiple NIC interfaces<br>so that I can monitor all the traffic | MVP | | |
| 2 | Functional | Identify FQDNs of end-points of all network connections | As a user<br>I want to see the FQDNs of all my network connections<br>so that I can classify & understand the origin of those connections | MVP | | |
| 3 | Functional | Identify application level protocols like GIT, VoIP, etc... | As a user<br>I want to see the application level protocols used<br>so that I can classify & understand the origin of the connections | Optional | | |
| 4 | Functional | Archive the meta-data from each sniffed connections | As a user<br>I want to analyse the raw data offline<br>so that I can can analyse the same data repeatedly and for newer patterns | MVP | | |
| 5 | Supportability | Provide a report of the network activity | As a user<br>I want to generate custom reports<br>so that I can analyse & understand the network patterns | Must-have | The reporting could evolve over time from a simple print the details to console to a DB archive to Power BI style reporting | |
| 6 | Functional | Identify open ports on the local network | As a user<br>I want to identify list of open ports within my networked devices<br>so that I can plug the gap from security point of view | Optional | | |
| 7 | Functional | Identify & alert network intrusion | As a user<br>I want to be alerted when a network intrusion happens<br>so that I can close the access path & reduce data breach | Optional | | |
| 8 | Functional | Monitor bandwidth usage on a per device basis | As a user<br>I want to know the bandwidth consumption on a per device basis<br>so that I can take informed decisions on limiting the bandwidth consumption | Optional | | |
| 9 | Functional | Identify an exploited device based on the traffic pattern | As a user<br>I want to know the exploited device<br>so that I can take measures to repair/clean/fix the system | Optional | | |
| 10 | Usability | Easy installation & execution | As a user<br>I want to have one-click installation & one-click execution<br>so that I can execute this sniffer at will and not worry about setup time | Must-have | | |
| 11 | Usability | Configurability | As a user<br>I want to auto-configuration (or one-time effort)<br>so that I can set it up & forget about it | Must-have | Auto-configuration is a desired feature. The one-time setup is a must-have | |
| 12 | Performance | Non-intrusive & minimal resource utilisation | As a user<br>I want to monitor in the background & non-intrusively<br>so that I can continue my daily operations & activities without any impact | Must-have | A CPU-utilization of less than 1% is ideal but a decent 5% can be considered too. The memory usage should not cross 4MB of RAM. | |
| 13 | Reliability | Capture all packets | As a user<br>I want to capture all the packets<br>so that this is a one-stop solution | Must-have | | |
| 14 | Supportability | Ability start & stop easily | As a user<br>I want to stop (or start) the application<br>so that I can do so if there is a performance degradation or other impacts to regular activity | MVP | | |
| 15 | Technical (Integration) | Importable package | As a vendor<br>I want to import PSA’s feature-set in to my application<br>so that I can perform custom analytics & UI to present to my users | Optional | | |
| 16 | Usability | Help documentation | As a user<br>I want to blah<br>so that I can blah | Good-to-have |  | |

***

## Release Criteria
### Functionality
\#1, \#2, \#4 & \#14 should be satisfied.

### Usability
\#10, \#11 should be satisfied.

### Reliability
\#11 should be satisfied.

### Performance
\#12 should be satisfied.

### Supportability
\#5 should be satisfied. 


***
## Timeline
| Event | Date |
| --- | --- |
| Desired Date of delivery for System Integration Test Phase | 12/01/2018 |
| Desired Date of delivery for Production | 12/31/2018 |