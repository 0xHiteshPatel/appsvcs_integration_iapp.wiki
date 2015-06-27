To integrate in the most flexible manner with third-party system we have to implement versioning in a flexible manner.  The version number of the template needs to convey three pieces of information:

 - The major version of the implementation layer
  - Conveys the major functionality and modes implemented by the template
 - The minor version of the implementation layer
  - Conveys the minor revision of the template.  Allows hotfixes, field-level option additions and custom extension changes without impacting northbound systems
 - The revision of the presentation layer
  - Conveys the version of the presentation layer data model that is exposed via a northbound API

Additionally we have to also create a unique object name for the template that is used within BIG-IP and BIG-IQ while maintaining support for previous versions of the template.

Assuming the following:
implementation_major = 0.1
implementation_minor = 002
presentation_rev     = 003

We substitue into this format:
Template Version: `v<implementation_major>(<implementation_minor)_<presentation_rev>`
BIG-IP/IQ Template Name: appsvcs_implementation_v<implementation_major>_<presentation_rev>

Resulting in:
Template Version: `v0.1(002)_003`
BIG-IP/IQ Template Name: appsvcs_implementation_v0.1_003

While this scheme is somewhat complex, we have little choice in the matter, because most northbound integrations require that we maintain a consistent copy of the template for each service deployment instance throughout the entire automation/orchestration stack.  This versioning system allows use to maintain full compatibility for existing service deployment, while still providing a mechanism to deploy new/hotfix versions of the template without service impacting outages at the data plane layer for existing service deployments.  