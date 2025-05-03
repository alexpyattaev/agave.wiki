# Objectives

* A tree of a specific fanout must be constructed covering all nodes, staked and unstaked.
* Each node must be visited by each shred exactly once
* Amount of traffic that a node handles should be proportional to stake it holds
* Computations per shred should not take > 10us
* Higher staked nodes should see shreds earlier.

# Extra constraints

* We do not want to have staked nodes forwarding shreds for unstaked ones. Unstaked nodes should take care of themselves.
* It should be improbable that the same propagation paths are chosen multiple times to avoid certain kinds of attacks

# Design

All nodes are split into 2 sets: staked and unstaked. 

The staked nodes are sorted by stake. Unstaked nodes are sorted by outset as indicated by gossip.

