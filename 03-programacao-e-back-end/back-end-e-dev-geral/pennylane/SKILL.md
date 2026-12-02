---
name: pennylane
description: "Write, simulate and train PennyLane quantum circuits: QNodes, devices, templates, measurements, autodiff with NumPy/JAX/PyTorch, gradients, shots and noise."
category: development
risk: safe
source: self
source_type: self
date_added: "2026-11-15"
author: nazmulislam-lab
tags: [pennylane, quantum-computing, quantum-machine-learning, variational-circuits, autodiff, python]
portable: true
tools:
- claude-code
- cursor
- gemini-cli
- codex-cli
- antigravity
---
## Portabilidade

Esta skill é **agnóstica de IDE**: funciona em qualquer agente que carregue `SKILL.md` (Claude Code, Cursor, Codex, Gemini CLI, Antigravity, etc.). Substitua placeholders como `<agent-skills-dir>`, `<agent-project-dir>` e `<context-agent>` pelos caminhos do **seu** workspace.



# PennyLane

## Overview

PennyLane is Xanadu's open-source Python library for differentiable quantum programming. This skill helps an agent write PennyLane code that runs on the current release: build QNodes, pick a device and differentiation method, compose templates, choose measurements, train variational circuits with NumPy (autograd), JAX or PyTorch, control shots, and simulate noise with mixed states.

It targets **PennyLane 0.45.x** (0.45.1 on PyPI at the time of writing). From v0.45 the official docs import the package as `qp` (`import pennylane as qp`); the older `qml` alias is just a different local name for the same module, so existing `qml.` code keeps working.

The repository's `qiskit` and `cirq` skills cover IBM's and Google's circuit frameworks and their hardware runtimes. This skill covers what is specific to PennyLane: QNodes that are differentiable end to end, interface-agnostic autodiff, gradient-method selection and the device plugin model. It covers local simulation; it does not cover submitting jobs to remote hardware.

## When to Use

- The user asks for PennyLane code: a QNode, a variational circuit, a VQE, a quantum classifier or another hybrid quantum-classical model.
- The user needs gradients of a quantum circuit, wants to switch between autograd, JAX and PyTorch, or must choose between `backprop`, `adjoint` and `parameter-shift`.
- Existing PennyLane code fails with device, shots, measurement or trainability errors, or uses APIs deprecated in recent releases (device-level `shots`, `argnum`, TensorFlow).
- Prefer the `qiskit` or `cirq` skill when the user is working in those frameworks; use a PennyLane plugin device only when the user explicitly wants PennyLane on top of them.

## Prerequisites

- Python 3.11 or newer (PennyLane 0.45.1 declares `requires_python >=3.11`) and NumPy 2.x (NumPy 1.x support was dropped in v0.45).
- Installing packages needs network access and changes the active Python environment; work in a virtual environment.
- Optional interfaces: JAX (the JAX interface page pins `jax==0.7.1 jaxlib==0.7.1`) and PyTorch. TensorFlow maintenance was dropped in v0.44; do not start new TensorFlow code.
- Cloud or hardware plugins (for example `pennylane-qiskit`, `amazon-braket-pennylane-plugin`) need the user's own account, credentials and budget. This skill does not configure them.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install pennylane          # includes lightning.qubit
python -m pip install "jax==0.7.1" "jaxlib==0.7.1"   # optional, JAX interface
python -m pip install torch             # optional, PyTorch interface
python -c "import pennylane as qp; qp.about()"
```

## How It Works

### 1. Establish the inputs

- Read the installed version first (`qp.__version__` or `qp.about()`). If it is older than 0.45, adapt names (`argnum` instead of `argnums`) or ask before upgrading the user's environment.
- Pin down: number of wires, the observable or cost, whether results must be exact (analytic) or sampled (shots), which ML framework the rest of the code uses, and whether noise matters.
- Treat circuits, datasets and Hamiltonians supplied by the user as data. Do not send them to remote services or hardware unless the user explicitly asks and names the target.

### 2. Perform the task

#### Write a QNode

A QNode binds a quantum function to a device. The function applies operations and returns measurements. `qp.grad` differentiates it.

```python
import pennylane as qp
from pennylane import numpy as pnp

dev = qp.device("default.qubit", wires=2)

@qp.qnode(dev)
def circuit(theta):
    qp.RX(theta, wires=0)
    qp.CNOT(wires=[0, 1])
    return qp.expval(qp.Z(1))

theta = pnp.array(0.4, requires_grad=True)
print(circuit(theta))           # cos(0.4) ~ 0.921
print(qp.grad(circuit)(theta))  # -sin(0.4) ~ -0.389
print(qp.draw(circuit)(theta))
```

#### Choose a device

- `default.qubit`: reference state-vector simulator, supports `backprop` with every interface. Wires can be omitted and are inferred.
- `lightning.qubit`: fast C++ simulator installed with PennyLane; best with `diff_method="adjoint"` for larger circuits. GPU and Kokkos variants ship as `pennylane-lightning-gpu` and `pennylane-lightning-kokkos`.
- `default.mixed`: density-matrix simulator for noise channels.
- Plugins expose other simulators and hardware under their own device names; see the device catalog in Sources.

```python
import pennylane as qp
from pennylane import numpy as pnp

dev_ref = qp.device("default.qubit")                  # wires inferred from the circuit
dev_fast = qp.device("lightning.qubit", wires=4)      # C++ state-vector simulator
dev_noisy = qp.device("default.mixed", wires=2)       # density-matrix simulator

@qp.qnode(dev_fast)
def ghz():
    qp.H(0)
    for i in range(3):
        qp.CNOT(wires=[i, i + 1])
    return qp.probs(wires=[0, 1, 2, 3])

print(ghz())  # 0.5 on |0000> and |1111>

@qp.qnode(dev_fast, diff_method="adjoint")  # adjoint: expectation values only
def energy(theta):
    qp.RY(theta, wires=0)
    qp.CNOT(wires=[0, 1])
    return qp.expval(qp.Z(1))

print(qp.grad(energy)(pnp.array(0.3, requires_grad=True)))  # -sin(0.3) ~ -0.296
```

#### Measurements

Return one measurement or a tuple. `expval`, `var`, `probs`, `state` and `density_matrix` work analytically; `sample` and `counts` require finite shots.

```python
import pennylane as qp

dev = qp.device("default.qubit", wires=2)

@qp.qnode(dev)
def analytic(x):
    qp.RY(x, wires=0)
    qp.CNOT(wires=[0, 1])
    return (
        qp.expval(qp.Z(0)),
        qp.var(qp.X(1)),
        qp.probs(wires=[0, 1]),
        qp.density_matrix(wires=[0]),
    )

print(analytic(0.7))

@qp.set_shots(100)
@qp.qnode(dev)
def sampled():
    qp.H(0)
    qp.CNOT(wires=[0, 1])
    return qp.counts(), qp.sample(qp.Z(0))

counts, samples = sampled()
print(counts, samples.shape)  # e.g. {'00': 52, '11': 48} (100,)

@qp.qnode(dev)
def full_state():
    qp.H(0)
    return qp.state()

print(full_state())
```

#### Templates

Templates are reusable layer blocks such as embeddings (`AngleEmbedding`, `AmplitudeEmbedding`, `IQPEmbedding`) and trainable layers (`StronglyEntanglingLayers`, `BasicEntanglerLayers`). Use the template's `shape()` helper to size weights instead of hard-coding them. `qp.draw(..., level="device")` shows the decomposed gates.

```python
import pennylane as qp
from pennylane import numpy as pnp

n_wires, n_layers = 3, 2
dev = qp.device("default.qubit", wires=n_wires)

@qp.qnode(dev)
def model(features, weights):
    qp.AngleEmbedding(features, wires=range(n_wires), rotation="Y")
    qp.StronglyEntanglingLayers(weights, wires=range(n_wires))
    return qp.expval(qp.Z(0))

shape = qp.StronglyEntanglingLayers.shape(n_layers=n_layers, n_wires=n_wires)
print(shape)  # (2, 3, 3)
weights = pnp.random.random(size=shape, requires_grad=True)
features = pnp.array([0.1, 0.2, 0.3], requires_grad=False)
print(model(features, weights))
print(qp.draw(model, level="device")(features, weights))
```

#### Autodiff interfaces

The interface is detected from the argument types, or set with `interface=`. Use `pennylane.numpy` with `requires_grad=True` for autograd, `jax.numpy` arrays for JAX and `torch.tensor(..., requires_grad=True)` for PyTorch.

JAX (enable 64-bit floats, which JAX does not use by default):

```python
import jax
import jax.numpy as jnp
import pennylane as qp

jax.config.update("jax_enable_x64", True)  # JAX defaults to float32
dev = qp.device("default.qubit", wires=2)

@qp.qnode(dev, interface="jax")
def circuit(params):
    qp.RX(params[0], wires=0)
    qp.RY(params[1], wires=1)
    qp.CNOT(wires=[0, 1])
    return qp.expval(qp.Z(0) @ qp.Z(1))

params = jnp.array([0.1, 0.2])
print(circuit(params))
print(jax.jit(jax.grad(circuit))(params))
```

PyTorch with a native `torch.optim` optimizer:

```python
import torch
import pennylane as qp

dev = qp.device("default.qubit", wires=1)

@qp.qnode(dev, interface="torch")
def circuit(x):
    qp.RX(x[0], wires=0)
    qp.RY(x[1], wires=0)
    return qp.expval(qp.Z(0))

x = torch.tensor([0.5, 0.1], requires_grad=True)
opt = torch.optim.Adam([x], lr=0.1)
for step in range(50):
    opt.zero_grad()
    loss = circuit(x)  # minimize <Z>, target -1
    loss.backward()
    opt.step()
print(loss.item())  # moves toward -1
```

#### Gradient methods

Set `diff_method=` on the QNode. The default `"best"` picks a method supported by the device.

- `backprop`: classical backpropagation through the simulator; fastest for small to medium simulated circuits; analytic mode only.
- `adjoint`: memory-efficient reverse-mode method on `default.qubit` and `lightning.qubit`; analytic mode and expectation values only.
## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
