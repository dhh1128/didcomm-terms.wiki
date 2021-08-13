## Definition

A [mediator](mediator) that has enough information to deliver messages to its [ultimate recipients](ultimate-recipients). In most routes that have a mediator, there is only one proximate mediator. However, it is possible to have more than one, if re-wrapping occurs. The following route illustrates this:

```
sender --> Bob's agency --> Bob's cloud agent 1 --> 
                             (rewrap for Bob's cloud agent 2)
                            mix network -->
                            Bob's cloud agent 2 --> Bob's mobile phone
```

Here, `Bob's cloud agent 1` has enough information to deliver directly to Bob's mobile phone, and is thus a *proximate mediator*. However, Bob has configured a policy where this agent re-wraps messages and sends them through a mix network like TOR, with `Bob's cloud agent 2` being the egress target. Once the message emerges from the mix network, `Bob's cloud agent 2` sees the same plaintext `Bob's cloud agent 1` did. It can then deliver to `Bob's mobile phone`, and is thus an additional proximate mediator.