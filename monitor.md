## Definition

A category of [role](role) that receives messages but never emits them. Some protocols may depend upon one or more roles from the `monitor` category. For example, a `transfer-money` protocol might include a monitor role named `standard-audit` that is notified when the value of the transaction exceeds a lower limit, and a monitor role named `uber-audit` that is notified when the value of the transaction exceeds a higher limit. Conceivably, the `transfer-money` protocol could fail if messages to these monitor roles are not delivered.

Monitor roles are distinguished from [listeners](listener) by the fact that they are named and designed into a protocol, with rules that describe how the roles affect state.