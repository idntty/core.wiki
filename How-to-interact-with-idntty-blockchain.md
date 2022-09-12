The IDNTTY decentralized network node provides several ways to interact with the network even without running its own node. By default, test network nodes running and maintained by IDNTTY provide the ability to communicate without a spare node of their own, either through the REST API or using the Lisk API Client.

The list of test network root nodes:
* tn-alpha.idntty.org
* tn-beta.idntty.org	
* tn-gamma.idntty.org

Each of the mechanisms of interaction with the public node of the network provides interaction using SSL, this should be taken into account when developing clients. By default, each node presents a convenient API:
* Port 8080 - for communication using the REST API
* Port 8090 - for interaction with the Lisk API Client(WS wrapper)