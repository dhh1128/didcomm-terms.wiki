## Definition

A mediator that is externally visible because it is exposed in a `service` block of the DID doc of a recipient. This can be done in one of two ways:

1. By making the DID of a third party (the mediator) the value of `serviceEndpoint`. (This is a common scenario with agencies.)
2. By adding the mediator's key to `routingKeys`. (This is a common scenario with cloud agents.)