# Conteúdo modularizado

- `parameter-shift`: evaluates shifted circuits (two per parameter for standard rotation gates); works with shots and on hardware.
- `finite-diff`, `hadamard` and `spsa` are also available; see the gradients documentation.

```python
import pennylane as qp
from pennylane import numpy as pnp

def make(device_name, diff_method):
    dev = qp.device(device_name, wires=2)

    @qp.qnode(dev, diff_method=diff_method)
    def circuit(w):
        qp.RX(w[0], wires=0)
        qp.RY(w[1], wires=1)
        qp.CNOT(wires=[0, 1])
        return qp.expval(qp.Z(1))

    return circuit

w = pnp.array([0.3, 0.8], requires_grad=True)
for device_name, method in [
    ("default.qubit", "backprop"),         # fastest for small simulated circuits
    ("lightning.qubit", "adjoint"),        # memory-efficient, simulators only
    ("default.qubit", "parameter-shift"),  # hardware-compatible, 2 evals per parameter
]:
    print(method, qp.grad(make(device_name, method))(w))
```

#### Shots

Device-level `shots=` is deprecated since v0.43. Set shots on the QNode (`@qp.qnode(dev, shots=1000)`) or with the `qp.set_shots` transform, which also switches an existing QNode back to analytic mode with `None` or to a shot vector with a list.

```python
import pennylane as qp
from pennylane import numpy as pnp

dev = qp.device("default.qubit", wires=1)

@qp.qnode(dev, shots=1000, diff_method="parameter-shift")
def circuit(x):
    qp.RX(x, wires=0)
    return qp.expval(qp.Z(0))

x = pnp.array(0.5, requires_grad=True)
print(circuit(x))                          # stochastic estimate of cos(0.5)
print(qp.grad(circuit)(x))                 # stochastic estimate of -sin(0.5)
print(qp.set_shots(circuit, None)(x))      # same circuit, analytic
print(qp.set_shots(circuit, [10, 100, 1000])(x))  # shot vector: one result per entry
```

#### Optimizers and variational workflows

With autograd, PennyLane ships `GradientDescentOptimizer`, `AdamOptimizer`, `QNGOptimizer`, `SPSAOptimizer`, `RotosolveOptimizer` and others; `step_and_cost` returns the new parameters and the previous cost. With PyTorch use `torch.optim`; with JAX use Optax.

Ground-state energy of a small Hamiltonian (VQE pattern), checked against exact diagonalization:

```python
import pennylane as qp
from pennylane import numpy as pnp

H = qp.Hamiltonian([0.5, 0.8, -0.3], [qp.Z(0), qp.X(0) @ qp.X(1), qp.Z(1)])
dev = qp.device("default.qubit", wires=2)

@qp.qnode(dev)
def energy(params):
    qp.RY(params[0], wires=0)
    qp.RY(params[1], wires=1)
    qp.CNOT(wires=[0, 1])
    qp.RY(params[2], wires=0)
    return qp.expval(H)

opt = qp.AdamOptimizer(stepsize=0.1)
params = pnp.array([0.1, 0.1, 0.1], requires_grad=True)
for step in range(150):
    params, e = opt.step_and_cost(energy, params)
print("final energy", energy(params))

exact = min(qp.eigvals(H))
print("exact ground energy", exact)
```

A small quantum classifier built from templates:

```python
import pennylane as qp
from pennylane import numpy as pnp

pnp.random.seed(0)
n_wires = 2
dev = qp.device("default.qubit", wires=n_wires)

@qp.qnode(dev)
def model(x, weights):
    qp.AngleEmbedding(x, wires=range(n_wires))
    qp.StronglyEntanglingLayers(weights, wires=range(n_wires))
    return qp.expval(qp.Z(0))

X = pnp.array([[0.0, 0.0], [0.0, 3.0], [3.0, 0.0], [3.0, 3.0]], requires_grad=False)
Y = pnp.array([1.0, -1.0, -1.0, 1.0], requires_grad=False)  # XOR-like labels in {-1, +1}

def cost(weights):
    preds = pnp.stack([model(x, weights) for x in X])
    return pnp.mean((preds - Y) ** 2)

shape = qp.StronglyEntanglingLayers.shape(n_layers=2, n_wires=n_wires)
weights = pnp.random.uniform(0, 2 * pnp.pi, size=shape, requires_grad=True)
opt = qp.AdamOptimizer(stepsize=0.1)
for step in range(100):
    weights, loss = opt.step_and_cost(cost, weights)
print("final loss", cost(weights))
print("predictions", pnp.sign(pnp.stack([model(x, weights) for x in X])))
```

#### Noise and mixed states

Use `default.mixed` with channels such as `DepolarizingChannel`, `AmplitudeDamping`, `PhaseDamping` and `BitFlip`, and read mixed-state quantities such as `density_matrix` and `purity`. To keep a noiseless circuit unchanged, build a `qp.NoiseModel` and apply it with `qp.add_noise`.

```python
import pennylane as qp

dev = qp.device("default.mixed", wires=2)

@qp.qnode(dev)
def noisy_bell(p):
    qp.H(0)
    qp.CNOT(wires=[0, 1])
    qp.DepolarizingChannel(p, wires=0)
    qp.AmplitudeDamping(0.1, wires=1)
    return qp.expval(qp.Z(0) @ qp.Z(1)), qp.purity(wires=[0, 1])

print(noisy_bell(0.0))
print(noisy_bell(0.2))

# Attach a noise model to an existing noiseless QNode instead of editing it
@qp.qnode(dev)
def bell():
    qp.H(0)
    qp.CNOT(wires=[0, 1])
    return qp.density_matrix(wires=[0, 1])

fcond = qp.noise.op_eq(qp.CNOT)
noise = qp.noise.partial_wires(qp.BitFlip, 0.05)
model = qp.NoiseModel({fcond: noise})
noisy = qp.add_noise(bell, model)
print(qp.draw(noisy)())
print(noisy().real.round(3))
```

#### Common pitfalls

- Plain NumPy arrays or Python floats are not trainable under autograd; `qp.grad` warns and returns `()`.
- `qp.grad`, `qp.jacobian`, `qp.jvp` and `qp.vjp` take `argnums` from v0.45 (previously `argnum`).
- `sample()` and `counts()` raise `DeviceError` in analytic mode; set shots.
- `backprop` and `adjoint` need analytic execution; with finite shots use `parameter-shift`.
- `adjoint` supports expectation values; requesting `probs` with it raises `QuantumFunctionError`.
- JAX defaults to float32; call `jax.config.update("jax_enable_x64", True)` at startup.
- PyTorch inputs in float32 are promoted to float64 inside QNodes, which increases memory use.
- Do not pass `shots=` to `qp.device` in new code, and do not start new TensorFlow-interface code.

```python
import numpy as np
import pennylane as qp
from pennylane import numpy as pnp

dev = qp.device("default.qubit", wires=1)

@qp.qnode(dev)
def circuit(x, y):
    qp.RX(x, wires=0)
    qp.RY(y, wires=0)
    return qp.expval(qp.Z(0))

# 1. Plain NumPy / Python floats are NOT trainable under the autograd interface:
#    qp.grad warns "Attempted to differentiate a function with no trainable parameters"
#    and returns an empty tuple.
print(qp.grad(circuit)(np.float64(0.2), np.float64(0.3)))  # ()

# 2. Fix: use pennylane.numpy with requires_grad, or name arguments with argnums
x = pnp.array(0.2, requires_grad=True)
y = pnp.array(0.3, requires_grad=False)
print(qp.grad(circuit)(x, y))                        # d/dx only
print(qp.grad(circuit, argnums=[0, 1])(0.2, 0.3))    # argnums (was argnum before v0.45)

# 3. sample()/counts() need finite shots; analytic mode raises DeviceError
@qp.qnode(dev)
def sampler(x):
    qp.RX(x, wires=0)
    return qp.sample(qp.Z(0))

try:
    sampler(0.1)
except qp.exceptions.DeviceError as err:
    print("DeviceError:", err)
print(qp.set_shots(sampler, 5)(0.1))

# 4. backprop and adjoint need analytic (shots=None) execution
@qp.qnode(dev, diff_method="backprop", shots=100)
def bad(x):
    qp.RX(x, wires=0)
    return qp.expval(qp.Z(0))

try:
    qp.grad(bad)(pnp.array(0.2, requires_grad=True))
except qp.exceptions.QuantumFunctionError as err:
    print("QuantumFunctionError:", err)
```

### 3. Verify the result

- Run the code. For small circuits, compare against a value you can compute by hand or by exact diagonalization (`qp.eigvals`), as the VQE example does.
- Check gradients by comparing two methods (for example `backprop` against `parameter-shift`), as in the gradient-method example.
- With shots, expect statistical error of order 1/sqrt(shots); report sampled numbers as estimates, not exact values.
- Print the circuit with `qp.draw` and confirm wires, gates and measurements match the request.
- If something cannot be run locally (a hardware plugin, a missing optional package), say so and do not report the expected output as a measured result.

## Examples

```text
User request: "Write a PennyLane VQE for H = 0.5 Z0 + 0.8 X0 X1 - 0.3 Z1 and check it."
Inputs: Hamiltonian coefficients and Pauli terms, 2 wires, analytic simulation.
Expected result: a QNode returning qp.expval(H), an AdamOptimizer loop, and a final
energy close to min(qp.eigvals(H)). Illustrative output from the example above on
PennyLane 0.45.1: final energy -1.13137 versus exact -1.13137.
```

```text
User request: "My PennyLane gradient comes back as an empty tuple."
Inputs: the user's QNode and call site.
Expected result: identify that the arguments are plain NumPy/float values under autograd,
then switch them to pennylane.numpy arrays with requires_grad=True or pass argnums.
```

## Limitations

- Written and tested against PennyLane 0.45.1 with pennylane-lightning 0.45.0, JAX 0.7.1 and PyTorch 2.9.1 (CPU) on Python 3.13. APIs listed in the deprecations page change between releases; re-check them for other versions.
- Does not cover Catalyst/`qp.qjit`, program capture, pulse programming, the `qchem` module, resource estimation or fault-tolerant tooling beyond naming them.
- Hardware and cloud plugin examples are not included and were not tested; device names, options, queue times and costs depend on the provider and the user's account.
- Small examples converge quickly. Do not infer that a larger variational model will train well; barren plateaus, local minima and shot noise need separate checks.
- Optimizer runs and sampled results are stochastic; the printed numbers in comments are illustrative.

## Safety and side effects

- Simulation runs locally and sends no data out. Installing packages with pip downloads from PyPI and changes the active environment.
- Hardware or cloud execution through plugins can consume paid credits and sends circuits to a third party. Do it only after the user explicitly names the provider, device and budget, and keep API tokens in the provider's own configuration or environment variables, never in code, outputs or tracked files.
- Long training loops and large wire counts can use significant CPU time and memory (state-vector memory doubles with each added wire). Start small and tell the user before scaling up.

## Sources and related skills

- PennyLane on PyPI (latest version, Python requirement): https://pypi.org/project/PennyLane/
- Installation: https://pennylane.ai/install
- Release notes (v0.45 changes: `qp` alias in docs, `argnums`, NumPy 2 requirement): https://docs.pennylane.ai/en/stable/development/release_notes.html
- Deprecations (device-level shots, TensorFlow): https://docs.pennylane.ai/en/stable/development/deprecations.html
- Quantum circuits and QNodes: https://docs.pennylane.ai/en/stable/introduction/circuits.html
- QNode API: https://docs.pennylane.ai/en/stable/code/api/pennylane.QNode.html
- `set_shots`: https://docs.pennylane.ai/en/stable/code/api/pennylane.set_shots.html
- Measurements: https://docs.pennylane.ai/en/stable/introduction/measurements.html
- Templates: https://docs.pennylane.ai/en/stable/introduction/templates.html
- Quantum operators and noise channels: https://docs.pennylane.ai/en/stable/introduction/operations.html
- Gradients, interfaces and optimizers: https://docs.pennylane.ai/en/stable/introduction/interfaces.html
- JAX interface: https://docs.pennylane.ai/en/stable/introduction/interfaces/jax.html
- PyTorch interface: https://docs.pennylane.ai/en/stable/introduction/interfaces/torch.html
- NumPy (autograd) interface: https://docs.pennylane.ai/en/stable/introduction/interfaces/numpy.html
- Parameter-shift gradient transform: https://docs.pennylane.ai/en/stable/code/api/pennylane.gradients.param_shift.html
- Noise models (`qp.noise`, `add_noise`): https://docs.pennylane.ai/en/stable/code/qml_noise.html
- `default.mixed` device: https://docs.pennylane.ai/en/stable/code/api/pennylane.devices.default_mixed.DefaultMixed.html
- Lightning simulators: https://docs.pennylane.ai/projects/lightning/en/stable/
- Device and plugin catalog: https://pennylane.ai/devices
- Related skills in this repository: `qiskit`, `cirq`.
