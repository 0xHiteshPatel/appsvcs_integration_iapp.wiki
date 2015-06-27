## Goals

The high level goals for this project are as follows:
 - Enable utilization of the full F5 L4-7 feature set while masking complexity from NorthBound systems
 - Cover the most common deployment use cases as standard, community supported, features
 - Provide simple extension mechanisms for customization that may be required in your environment
 - Minimize (over time) changes to the NorthBound API Data Model
 - Normalize F5 specific configuration as much as possible between all integrations
 - Rapidly deliver new features and functionality
 - Support a broad range of F5 BIG-IP software releases

## iApp Basics & Constraints

**For full documentation on iApp's please refer to the [F5 DevCentral iApp Wiki](https://devcentral.f5.com/wiki/iApp.HomePage.ashx).  This documentation is limited to explaining how we utilize the iApp infrastructure with this particular project.**

### Basic Terms
 - iApp template: A file (.tmpl extension) that contains the [tmsh](https://devcentral.f5.com/wiki/TMSH.HomePage.ashx) importable definition of an iApp.  The template contains the implementation and presentation layers along with other settings
 - Presentation layer: The [APL](https://devcentral.f5.com/wiki/iApp.APL.ashx) definition of the user interface and API data model for the iApp template
 - Implementation layer: The TCL based [tmsh scripting language] that actually processes input defined in the presentation layer and deploys a configuration on the BIG-IP device
 - [North|South]bound: The direction of API calls in an implementation.  Northbound generally implies integration with another system or product through a standardized API (REST, SOAP, etc).  Southbound generally implies vendor specific integration through open or non-standards based APIs.
 - BIG-IP: The data plane element that executes the implementation layer code of an iApp template and deploys a config to process network traffic.
 - BIG-IQ: The *optional* control plane element that interacts with and manipulates the presentation layer of an iApp.

### Presentation Layer Contraints

To provide the broadest compatibility with third-party systems we implement a very simple presentation layer.  No programmatic logic is implemented by this iApp (even though APL supports this).  The reasoning behind this is that there is no reliable, standard way to execute logical arguments in third party systems.  A simple example is using a 'choice' field to render a dropdown and exposing different template options based on the users choice.  If we implemented this sort of functionality in the presentation layer it would immediately break as soon as we tried to integrate with a third-party system that doesn't support APL.  

As a result of not implementing any logic we are able to present a simple data model via REST and SOAP APIs and implement all programmatic logic within the implementation layer.

### Implementation Layer Constraints

Within the implementation layer we have a lot more flexibility in how features are implemented.  Generally, anything is possible, however we take care to implement features in a manner that can work with all possible integrations.  

All deployments are fully [partition](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/bigip-user-account-administration-11-6-0/2.html) and [route-domain](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/tmos-routing-administration-11-6-0/8.html?sr=46484259) aware to enable full multi-tenancy.  When running in Standalone mode users may choose to simply use the Common partition and route-domain 0 to achieve a non-multi-tenant config, however, the implementation of all features should enable multi-tenancy by default.

Furthermore, all implementation layer code must be compatible with all modes unless specifically enabled only for a particular mode and documented clearly.  Introduction of additional presentation layer fields for mode-specific options should be avoided if all possible to maintain the simplest possible user and API interface.

## Versioning

To integrate in the most flexible manner with third-party system we have to implement versioning in a flexible manner.  The version number of the template needs to convey three pieces of information:

 - The major version of the implementation layer
  - Conveys the major functionality and modes implemented by the template
 - The minor version of the implementation layer
  - Conveys the minor revision of the template.  Allows hotfixes, field-level option additions and custom extension changes without impacting northbound systems
 - The revision of the presentation layer
  - Conveys the version of the presentation layer data model that is exposed via a northbound API

Additionally we have to also create a unique object name for the template that is used within BIG-IP and BIG-IQ while maintaining support for previous versions of the template.

Assuming the following:  
- implementation_major = **0.1**
- implementation_minor = **002**
- presentation_rev     = **003**

We substitute into this format:  
- Template Version: **v\<implementation_major\>(\<implementation_minor\>)_\<presentation_rev\>**
- BIG-IP/IQ Template Name: **appsvcs_implementation_v\<implementation_major\>_\<presentation_rev\>**

Resulting in:  
- Template Version: **v0.1(002)_003** 
- BIG-IP/IQ Template Name: **appsvcs_implementation_v0.1_003**

While this scheme is somewhat complex, we have little choice in the matter, because most northbound integrations require that we maintain a consistent copy of the template for each service deployment instance throughout the entire automation/orchestration stack.  This versioning system allows use to maintain full compatibility for existing service deployment, while still providing a mechanism to deploy new/hotfix versions of the template without service impacting outages at the data plane layer for existing service deployments.  