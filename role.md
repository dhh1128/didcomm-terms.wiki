## Definition

A distinctive perspective (entailing responsibilities and privileges) that a [party](party) takes in a [protocol](protocol).

This perspective is manifested in three general ways:

1. By the behavioral expectations that a party assumes in a protocol. For example, the role of `auctioneer` and the role of `bidder` are expected to behave differently in an `auction` protocol.
1. By the messages that a party emits and processes.
1. By the rules that govern how the state of the role evolves.

Like parties, roles are often known at the start of the protocol &mdash; but this is not a requirement.

The number of roles in a protocol is not necessarily equal to the number of participants. In a `classroom` protocol, there may be only two roles, `teacher` and `student` &mdash; but there may be two parties playing the `teacher` role and a dozen playing the `student` role. In a `board-of-trustees` protocol, the `chair` role and a `board-member` role may be assigned to a single party.
