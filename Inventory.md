
| Name       | IP Address                         | Description                                                                          |
| ---------- | ---------------------------------- | ------------------------------------------------------------------------------------ |
| [[FW01]]   | WAN: 10.0.17.50<br>LAN: 172.16.1.2 | PFSense firewall                                                                     |
| [[Docker]] | 172.16.1.5                         | Ubuntu<br>Docker<br>Containerized CMS                                                |
| [[DHCP01]] | 172.16.1.10                        | Rocky<br>Redundant DHCP<br>Controlled via ansible<br>.100-.150                       |
| [[DHCP02]] | 172.16.1.11                        | Rocky<br>Redundant DHCP<br>Controlled via ansible<br>.100-.150                       |
| [[DC01]]   | 172.16.1.12                        | Sever 2019 Core<br>Redundant ADDS and DNS                                            |
| [[DC02]]   | 172.16.1.13                        | Sever 2019 Core<br>Redundant ADDS and DNS                                            |
| [[MGMT01]] | 172.16.1.14                        | Sever 2019 GUI                                                                       |
| [[MGMT02]] | 172.16.1.18                        | Ubuntu<br>Ansible/Network Management                                                 |
| [[WKS01]]  | DHCP Client                        | Windows 10<br>Domain joined                                                          |
| [[WKS02]]  | DHCP Client                        | Windows 10<br>Domain joined                                                          |
| [[DFS01]]  | 172.16.1.16                        | Server 2019 Core<br>Distributed File System<br>Stores Domain User Profiles & Desktop |
| [[DFS02]]  | 172.16.1.17                        | Server 2019 Core<br>Distributed File System<br>Stores Domain User Profiles & Desktop |
| [[UTIL]]   | 172.16.1.15                        | Rocky<br>Domain joined                                                               |
