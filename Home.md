[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/K3K6M2V13) or [Stripe](https://buy.stripe.com/cN23dy0hd0gW5nq3cc) directly

This module helps you generate triggers by pairing events with conditions and actions. You can find the menu to create the triggers in the settings.

![](./images/thermal-nimbus.webp)

# Trigger

A trigger is a workflow blueprint composed of different nodes connected to each other and triggered by an event.

# Sub-Trigger

A sub-trigger is a subset of a trigger not associated to any node event, it can be used in regular triggers as a node.

# Node

A node is the representation of a piece of logic within the module, nodes call on each other for execution or data query.

# Bridges

Bridges are simple connections between nodes which carry no context or data, they are only there to order the execution of nodes.
All nodes (excluding variable & value nodes which are queried and never executed) have an `in` bridge and most of them have a `out` while others have more complex output bridges to branch out depending on the resulting logic of the executed node.

# Inputs

Inputs are entries/connections used to feed data into a node, they can either be directly provided via their field (if any) or by linking to the output of another node.

# Ouputs

Outputs are connections that provide data to be used by other nodes, the data depends on the state of the node logic when and only if it was executed.
