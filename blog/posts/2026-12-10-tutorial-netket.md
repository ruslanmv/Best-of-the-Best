---
title: "netket: simulate quantum systems with machine learning"
date: 2026-12-10T09:00:00+00:00
last_modified_at: 2026-12-10T09:00:00+00:00
topic_kind: "tutorial"
topic_id: "netket"
topic_version: 1
categories:
  - Engineering
  - AI
tags:
  - netket
  - quantum-computing
  - machine-learning
  - quantum-systems
  - simulations
  - variational-states
  - quantum-algorithms
excerpt: "netket is a python library for studying quantum many-body systems. learn how to use it for simulating quantum dynamics, finding ground states, and exploring quantum phases of matter."
header:
  overlay_image: /assets/images/2026-12-10-tutorial-netket/header-ai-abstract.jpg
  overlay_filter: 0.5
  teaser: /assets/images/2026-12-10-tutorial-netket/teaser-ai.jpg
toc: true
toc_label: "Table of Contents"
toc_sticky: true
author: "Ruslanmv"
sidebar:
  nav: "blog"
---

## Introduction

NetKet is a Python library for studying quantum many-body systems using machine learning techniques. It provides a powerful framework for simulating quantum systems and exploring their ground states and dynamics. NetKet is crucial for researchers and practitioners working in quantum computing and machine learning, offering advanced algorithms and tools for the simulation of quantum systems. Readers will learn how to use NetKet to simulate quantum systems, understand its key features, and apply it to real-world problems.

## Overview

NetKet offers a wide range of functionalities, including the ability to define lattices, Hamiltonians, Markov chains, and variational states. It supports both classical and quantum Monte Carlo methods, making it a versatile tool for quantum system simulation. NetKet is used in various fields such as condensed matter physics, quantum chemistry, and quantum information theory, particularly for studying quantum phases of matter and quantum algorithms. The current version is 3.1.0, which requires Python 3.8 or higher. The last release was on February 1, 2023.

## Getting Started

To install NetKet, users can use pip:
```bash
pip install netket
```
The installation process is straightforward and well-documented. Here is a quick example to get you started:

```python
import netket as nk

# Define a hypercube lattice with periodic boundary conditions
g = nk.graph.Hypercube(length=20, n_dim=2, pbc=True)

# Define a local Hamiltonian
h = nk.operator.LocalOperator(g, [1.0] * g.n_nodes)

# Define a Restricted Boltzmann Machine (RBM) spin machine
s = nk.machine.RbmSpin(g, 1)

# Define a Metropolis local sampler
sa = nk.sampler.MetropolisLocal(s)

# Define an optimizer
ol = nk.optimizer.Sgd(0.2)

# Enable mixed gradient
sa.mixed_grad = True

# Define a trainer
op = nk.training.MiniBatchTrainer(sa, ol, [h], n_samples=1000)
```

## Core Concepts

NetKet's core functionality includes defining and manipulating quantum systems, simulating their dynamics, and finding ground states using machine learning techniques. It supports various types of Hamiltonians and variational states. The API is well-structured and easy to navigate, with key functions including `netket.graph`, `netket.operator`, `netket.machine`, and `netket.sampler`.

Here is an example of how to use these components:

```python
import netket as nk

# Define a hypercube lattice with periodic boundary conditions
g = nk.graph.Hypercube(length=20, n_dim=2, pbc=True)

# Define a local Hamiltonian
h = nk.operator.LocalOperator(g, [1.0] * g.n_nodes)

# Define a Restricted Boltzmann Machine (RBM) spin machine
s = nk.machine.RbmSpin(g, 1)

# Define a Metropolis local sampler
sa = nk.sampler.MetropolisLocal(s)

# Define an optimizer
ol = nk.optimizer.Sgd(0.2)

# Enable mixed gradient
sa.mixed_grad = True

# Define a trainer
op = nk.training.MiniBatchTrainer(sa, ol, [h], n_samples=1000)
```

## Practical Examples

### Example 1: Defining and Simulating a Quantum Lattice System

This example demonstrates how to define a lattice and simulate a quantum system:

```python
import netket as nk

# Define a hypercube lattice with periodic boundary conditions
g = nk.graph.Hypercube(length=20, n_dim=2, pbc=True)

# Define a local Hamiltonian
h = nk.operator.LocalOperator(g, [1.0] * g.n_nodes)

# Define a Restricted Boltzmann Machine (RBM) spin machine
s = nk.machine.RbmSpin(g, 1)

# Define a Metropolis local sampler
sa = nk.sampler.MetropolisLocal(s)

# Define an optimizer
ol = nk.optimizer.Sgd(0.2)

# Enable mixed gradient
sa.mixed_grad = True

# Define a trainer
op = nk.training.MiniBatchTrainer(sa, ol, [h], n_samples=1000)

# Run the simulation
op.run(100)
```

### Example 2: Finding the Ground State of a Quantum System

This example shows how to find the ground state of a quantum system:

```python
import netket as nk

# Define a hypercube lattice with periodic boundary conditions
g = nk.graph.Hypercube(length=20, n_dim=2, pbc=True)

# Define a local Hamiltonian
h = nk.operator.LocalOperator(g, [1.0] * g.n_nodes)

# Define a Restricted Boltzmann Machine (RBM) spin machine
s = nk.machine.RbmSpin(g, 1)

# Define a Metropolis local sampler
sa = nk.sampler.MetropolisLocal(s)

# Define an optimizer
ol = nk.optimizer.Sgd(0.2)

# Enable mixed gradient
sa.mixed_grad = True

# Define a trainer
op = nk.training.MiniBatchTrainer(sa, ol, [h], n_samples=1000)

# Run the simulation
op.run(100)
```

## Best Practices

- **Tips and Recommendations:** Users should follow the latest documentation and releases for the best experience. It is recommended to use the latest stable version (3.1.0) as provided in the README.
- **Common Pitfalls:** Users should avoid deprecated features and follow the guidelines for optimal performance. The package is actively maintained, and staying updated is crucial.

## Conclusion

NetKet is a powerful and well-maintained library for simulating quantum systems. It offers a wide range of functionalities and is actively developed. The latest version and code examples are up-to-date, and there are no deprecated features or removed functions in the current version. Users are encouraged to follow the latest documentation and releases for the best experience.

## Tutorials and Examples

For more detailed information and examples, refer to the following resources:
- [Getting Started Tutorial](https://netket.org/tutorials/getting_started/)
- [Tutorials and Examples](https://netket.org/tutorials/)

---

<small>Powered by Jekyll & Minimal Mistakes.</small>
