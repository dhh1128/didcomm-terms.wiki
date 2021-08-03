## Definition

An entity that observes a [protocol](protocol) without emitting any messages and that requires no accommodation in protocol design. A listener is NOT the same as a [monitor](monitor) or an [eavesdropper](eavesdropper).

In human communication, if Alice is having a phone call with Bob, she can add a listener simply by waving Carol over and activating the speaker on her phone. As long as Carol is silent, she retains her pure listener status.

In DIDComm, a participant can add a listener to a protocol in two ways:

1. By relaying plaintext messages.
1. By including the listener's `keyAgreement` key in a DID doc, and relaying encrypted messages.

