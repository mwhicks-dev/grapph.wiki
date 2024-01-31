# Iteration 2

## Overview

Iteration 2 will step beyond the core features needed for graph abstractions, and focus on enhancements that are useful for software. We will be implementing the following features:

* [#3](https://github.com/mwhicks-dev/grapph/issues/3) (remove vertices/edges)
* [#4](https://github.com/mwhicks-dev/grapph/issues/4) (vertex state)
* [#5](https://github.com/mwhicks-dev/grapph/issues/5) (edge weight)
* [#6](https://github.com/mwhicks-dev/grapph/issues/6) (update vertices/edges)

## Requirements

### Functional Requirements

* F1. A library user should be able to remove a vertex from a graph so that the graph can more easily be maintained given changes to the system the user is abstracting.
* F2. A library user should be able to remove an edge from a graph so that the graph can be maintained given changes to the system the user is abstracting.
* F3. A library user should be able to encode information related to vertices so that they can more easily associate graph vertices with the features they represent.
* F4. A library user should be able to encode a weight into edges so that edge weights are available when needed.
* F5. A library user should be able to update vertex state or edge weight so that the graph can more easily be maintained given changes to the system the user is abstracting.

### Nonfunctional Requirements

* NF1. When a vertex is removed from a graph, all relevant encoded information should also be removed; that is, each neighbor of the vertex should no longer regard the removed vertex as its neighbor, and the neighbor set of the removed vertex should also be removed, and so on.
* NF2. When an edge is removed, all relevant encoded information about *only the edge* should be removed. Besides adjacencies, degree, etc. nothing about the incident vertices should be changed.
* For simplicity, vertex state and graph weight will be stored by-value. This reduces the need to maintain several different items in complex software and encourages use of CRUD HTTP operators for clean implementation.

## Design

### UML

The UML design has been extended for this iteration. Until each of the issues associated with this iteration have been completed, this may not be final.

![I2 UML](https://github.com/mwhicks-dev/grapph/blob/software_extensions/docs/i2_uml.png?raw=true)

I've opted to make `grapph::FeatureGraph<T>`, an extension of `grapph::Graph`, instead of simply updating the existing `grapph::Graph` class. This will allow the `grapph::Graph` comparison functions (isomorphism, invariance) to hold up even if two `grapph::FeatureGraph`s are implemented with types `A` and `B` where `A != B`. More generally, implementing some of the new features in this way will stop the old functionality from breaking, which is good; better to extend than to change everything. Any method declarations in `grapph::FeatureGraph` that already existed in `grapph::Graph` will be overriden in `grapph::FeatureGraph`, as they will behave differently. The `grapph::FeatureGraph::default_state_constructor` will throw a `std::invalid_argument`, and is defined in the header.