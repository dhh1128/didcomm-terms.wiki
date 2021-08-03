## Definition

An entity that sends messages and/or is addressed as the recipient of messages in a [protocol](protocol).

Imagine that Alice wants to introduce Bob to Carol using an `introduction` protocol, and that each of these three [parties](party) has a cloud agent, a laptop, and a phone. If they engage in the protocol using only phones, then the agents on their phones are the *participants*. (Agents on the laptops or in the cloud might be [observers](observers), depending on whether they listen in.)

If the phones talk directly to one another over Bluetooth, their participant status may be obvious. However, even if the phones leverage push notifications and HTTP such that cloud agents help with routing, only the phone agents are participants, because only the agents on the phones maintain state for the protocol underway.