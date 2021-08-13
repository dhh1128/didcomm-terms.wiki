## Definition

In a DIDComm route, an entity that decrypts an [anoncrypted](anoncrypt) message containing a `forward` message as plaintext, and that sends the inner payload [destward](destward). Most mediators are [externally known](externa-mediator), but [internal mediators](internal-mediator) are also possible. Mediators usually forward the encrypted payload of their own plaintext message, but they can also be instructed to [rewrap ](rewrap) the encrypted payload instead. Contrast [relay](relay).

