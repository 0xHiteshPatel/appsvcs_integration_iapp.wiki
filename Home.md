## Application Services Integration iApp Wiki.

### Overview

The purpose of this repository is to provide an [iApp](https://devcentral.f5.com/wiki/iApp.HomePage.ashx) template that can be used to automate and orchestrate Layer 4-7 applications service deployments using [F5 Networks BIG-IP/BIG-IQ Products](https://www.f5.com).  Additionally, this iApp serves as a common integration point for third party SDN/NFV/Automation/Orchestration products.

The iApp supports multiple modes of operation:
 - **[released]** Standalone: Used to automate L4-7 service deployment driven by BIG-IP
 - **[released]** BIG-IQ: Used to automate L4-7 service deployment driven by BIG-IQ Cloud
 - **[released]** Cisco APIC: Used to automate L4-7 Service Graphs from [Cisco Systems APIC Controller](http://www.cisco.com/c/en/us/products/cloud-systems-management/application-policy-infrastructure-controller-apic/index.html)
 - **[released]** VMware NSX: Used to automate L4-7 Service Insertion from [VMware NSX](http://www.vmware.com/products/nsx)

This repository utilizes GitFlow.  As a result of this the most up to date code lives in the [develop](https://github.com/0xHiteshPatel/appsvcs_integration_iapp/tree/develop) branch.  As the template matures and end-to-end testing is completed new releases will be branched into a specific release and merged into the [master](https://github.com/0xHiteshPatel/appsvcs_integration_iapp/tree/master) branch.

Please use the [GitHub Issues](https://github.com/0xHiteshPatel/appsvcs_integration_iapp/issues) to report any bugs or feature requests.  While the principle contributors at this time are employed by F5 Networks, this does not imply any official support by F5 Networks.  

### Index

 - [Design Methodology/Goals](https://github.com/0xHiteshPatel/appsvcs_integration_iapp/wiki/Design-Methodology-Goals)
  - [iApp Basics & Constraints](https://github.com/0xHiteshPatel/appsvcs_integration_iapp/wiki/Design-Methodology-&-Goals#iapp-basics--constraints)
  - [Versioning](https://github.com/0xHiteshPatel/appsvcs_integration_iapp/wiki/Design-Methodology-&-Goals#versioning)
 - [Supported Products & Modes](https://github.com/0xHiteshPatel/appsvcs_integration_iapp/wiki/Supported-Products-&-Modes)
 - Installation
  - [Standalone (BIG-IP only)](https://github.com/0xHiteshPatel/appsvcs_integration_iapp/releases/download/v1.0_001/appsvcs_lab_guide_v1.0.pdf)
  - [BIG-IQ Cloud](https://github.com/0xHiteshPatel/appsvcs_integration_iapp/releases/download/v1.0_001/appsvcs_lab_guide_v1.0.pdf)
  - Cisco APIC
 - [Supported Options](https://github.com/0xHiteshPatel/appsvcs_integration_iapp/blob/develop/OPTIONS.md)
 - Troubleshooting