## Overview

**The Trails framework has exactly one feature: the ability to harmoniously manage Trailpacks.** The capability available to the developer is thus an emergent property of the Trailpacks the user has installed.

Trails is **not** a software library of libraries, e.g. Spring, Sails.js, which accrues bloat and entropy over time. Trails behaves like an operating system kernel, which manages resources and defines interfaces through which the resources can communicate with one another. A particular combination of Trailpacks in a Trails application can be thought of similarly to the ecosystem of Linux distributions. The underlying kernel is "Linux", but the packages included and the functionality exposed to the user is customized by the distribution.

## Trailpack Lifecycle

Trails defines the an interface called the Trailpack Lifecycle which inform how Trailpacks are loaded and managed.

### Lifecycle Stages

Trailpacks are loaded in three stages: Validate, Configure, and Initialize. All Trailpacks must complete each stage before the next stage begins.

### Lifecycle Configuration

Each Trailpack declares a set of events as preconditions and postconditions for each Lifecycle Stage. This allows Trails to determine the optimal load order for a set of Trailpacks. 

### Lifecycle API

Each Trailpack implements a method corresponding to each lifecycle stage.
- [validate](https://github.com/trailsjs/trailpack#validate)
- [configure](https://github.com/trailsjs/trailpack#configure-1)
- [initialize](https://github.com/trailsjs/trailpack#initialize)

A Trailpack can do anything it wishes. [trailpack-hapi](https://github.com/trailsjs/trailpack-hapi), for example, configures and starts up a [Hapi](https://hapijs.com/) server; [trailpack-graphql](https://github.com/langateam/trailpack-graphql) compiles a GraphQL schema and accepts GraphQL queries.

## Theory

The design of the Trailpack loading system is based on both practical and academic concerns.

### Node EventEmitter

### The Tuple Space

### Inversion of Control