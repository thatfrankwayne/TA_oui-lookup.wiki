## Install TA_oui-lookup

### Search Heads

Install the TA on any search head that needs OUI lookup functionality. For search head clusters, the TA can be distributed to search heads by the cluster deployer.

The TA is only used on a search head. There is no need to install it on any instance that does not perform search.

### Considerations for Automatic Table Updates

The TA downloads an updated OUI table from the IEEE every week. To succeed, the search head must be able to reach *standards-oui.ieee.org* on port 443/TCP.
