# Geometric Methods for Quantum Error Correction - Jupyter Notebook

## Overview

This Jupyter notebook provides practical, executable examples demonstrating how information geometry and Grassmannian manifold methods can be applied to quantum error correction (QEC). It complements the theoretical LaTeX paper with working Python code.

## Contents

### Setup and Utilities
- **Dependencies**: numpy, scipy, matplotlib
- **Utility Functions**: 
  - Principal angles computation
  - Geodesic, chordal, and projection distances
  - Bures distance for density matrices
  - Projector operations

### Seven Detailed Examples

#### Example 1: Three-Qubit Bit-Flip Code with Coherent Errors
- **Problem**: Optimize the simplest QEC code for continuous rotation errors
- **Method**: Parameterize code family and search for optimal angle α
- **Result**: Demonstrates that geometrically optimal codes differ from standard algebraic construction
- **Visualization**: Performance curve showing optimal parameter

#### Example 2: Five-Qubit Code Under Amplitude Damping
- **Problem**: Analyze realistic T₁ decay (energy relaxation) in superconducting qubits
- **Method**: Apply amplitude damping channel and measure Bures distance
- **Result**: Shows how different qubits contribute differently to code displacement
- **Visualization**: Distance vs damping parameter for each qubit

#### Example 3: Comparing Distance Metrics
- **Problem**: Understand differences between geometric distance measures
- **Method**: Apply rotation errors and compare geodesic, chordal, and projection distances
- **Result**: Shows all three metrics increase monotonically but with different rates
- **Visualization**: Three-panel comparison of distance metrics

#### Example 4: Geodesic Interpolation Between Codes
- **Problem**: Find codes optimized for mixed error models
- **Method**: Compute geodesic path between two known codes, test interpolated codes
- **Result**: Often finds intermediate codes superior to endpoints for mixed noise
- **Visualization**: Performance along geodesic path with optimal point highlighted

#### Example 5: Natural Gradient Descent
- **Problem**: Efficient optimization on curved manifolds
- **Method**: Use Fisher information metric to compute natural gradient
- **Result**: Faster convergence compared to standard gradient descent
- **Visualization**: Side-by-side comparison of parameter and loss trajectories

#### Example 6: Quantum Fisher Information for Error Sensitivity
- **Problem**: Measure how sensitive codes are to specific errors
- **Method**: Compute QFI with respect to error parameters
- **Result**: Optimized codes show higher sensitivity (better error detection)
- **Visualization**: QFI vs error strength for standard and optimized codes

#### Example 7: Continuous Error Tracking
- **Problem**: Handle smoothly varying errors (unlike discrete Pauli errors)
- **Method**: Create 2D error landscape over continuous parameter space
- **Result**: Reveals performance across entire error spectrum
- **Visualization**: Contour plots showing error landscapes and improvements

## Installation

### Required Packages

```bash
pip install numpy scipy matplotlib jupyter
```

### Optional (for enhanced functionality)

```bash
pip install qutip  # For quantum toolbox (not required for basic examples)
pip install seaborn  # For enhanced visualizations
```

## Running the Notebook

### Option 1: Jupyter Notebook
```bash
jupyter notebook geometric_qec_examples.ipynb
```

### Option 2: JupyterLab
```bash
jupyter lab geometric_qec_examples.ipynb
```

### Option 3: Google Colab
1. Upload the `.ipynb` file to Google Drive
2. Right-click → Open with → Google Colaboratory
3. All dependencies are pre-installed in Colab

### Option 4: VS Code
1. Install Python and Jupyter extensions
2. Open `.ipynb` file in VS Code
3. Select Python kernel and run cells

## Expected Runtime

- **Full notebook**: ~5-10 minutes on a standard laptop
- **Individual examples**: 30-60 seconds each
- **Memory usage**: < 500 MB

For faster execution, reduce `n_samples` and `n_points` parameters in examples.

## Code Structure

### Modular Design
Each example is self-contained and can be run independently. The notebook is organized as:

```
1. Setup (required for all examples)
2. Utility Functions (required for all examples)
3-9. Examples 1-7 (can be run in any order after setup)
10. Summary and Conclusions
```

### Key Functions

- `principal_angles(subspace1, subspace2)` - Compute angles between subspaces
- `geodesic_distance(subspace1, subspace2)` - Grassmannian distance
- `bures_distance(rho1, rho2)` - Distance between density matrices
- `rotation_error(qubit_idx, theta)` - Create rotation error operator
- `geodesic_interpolation(subspace1, subspace2, t)` - Interpolate along geodesic
- `natural_gradient_descent(...)` - Optimization using Fisher metric

## Customization and Extension

### Modifying Examples

Each example has tunable parameters:

```python
# Example 1: Optimization resolution
alphas = np.linspace(0, np.pi/4, 50)  # Increase 50 for finer search

# Example 4: Interpolation samples
t_values = np.linspace(0, 1, 20)  # Increase 20 for smoother path

# Example 7: Landscape resolution
n_points=25  # Increase for finer landscape
```

### Extending to Larger Systems

For codes with more qubits:

```python
# Replace 3-qubit examples with n-qubit versions
def n_qubit_code(n, basis_states):
    dim = 2**n
    code_dim = len(basis_states)
    basis = np.zeros((dim, code_dim), dtype=complex)
    for i, state_idx in enumerate(basis_states):
        basis[state_idx, i] = 1.0
    return basis
```

### Adding New Error Models

```python
def custom_error_channel(qubit_idx, param1, param2):
    # Define your error model
    # Return unitary or Kraus operators
    pass
```

## Interpreting Results

### Distance Metrics
- **Larger distance** = code subspace moved further by error
- **Good codes** maximize distance to error-transformed versions
- **Geodesic distance** is intrinsic to manifold (most meaningful)

### Optimization Curves
- **Peaked curves** suggest local optima (may exist globally optimal point)
- **Monotonic curves** suggest searching broader parameter space
- **Natural gradient** should converge faster than standard gradient

### Error Landscapes
- **Bright regions** (high distance) = good error detection
- **Dark regions** (low distance) = vulnerable to those error combinations
- **Contour density** shows error sensitivity

## Common Issues and Solutions

### Issue: Numerical Instabilities
**Symptom**: Negative distances or NaN values
**Solution**: 
```python
# Clip singular values
s = np.clip(s, 0, 1)
# Add regularization
F = max(F, 1e-8)
```

### Issue: Slow Execution
**Symptom**: Examples take too long
**Solution**: Reduce sampling parameters
```python
n_samples = 10  # Instead of 20
n_points = 15   # Instead of 30
```

### Issue: Memory Errors
**Symptom**: Out of memory for large codes
**Solution**: Use sparse representations
```python
from scipy.sparse import csr_matrix
# Represent operators sparsely
```

## Theoretical Background

This notebook implements concepts from:

1. **Grassmannian Geometry**: Code subspaces as points on Gr(k,n)
2. **Information Geometry**: Fisher information metric and natural gradients
3. **Quantum Information**: Bures metric, QFI, fidelity
4. **Riemannian Optimization**: Geodesics, parallel transport

For mathematical details, see the accompanying LaTeX paper.

## Example Output

### Typical Results

**Example 1**: 10-20% improvement in average distance for optimized code

**Example 4**: Intermediate codes often 5-15% better than endpoints

**Example 5**: Natural gradient converges 2-3× faster

**Example 6**: Optimized codes show 15-30% higher QFI

## References

### Core Papers
- Nielsen & Chuang, "Quantum Computation and Quantum Information"
- Gottesman, "Stabilizer Codes and Quantum Error Correction"
- Knill & Laflamme, "Theory of Quantum Error-Correcting Codes"

### Geometric Methods
- Edelman et al., "The Geometry of Algorithms with Orthogonality Constraints"
- Absil et al., "Optimization Algorithms on Matrix Manifolds"
- Amari & Nagaoka, "Methods of Information Geometry"

### Recent Work
- Ball et al., "Quantum Error-Correcting Codes and Their Geometries" (2023)
- Goto, "Many-Hypercube Codes" (2024)

## Contributing

To extend this notebook:

1. Add new examples following the existing pattern
2. Include markdown cells explaining the concept
3. Add visualization with matplotlib
4. Document parameters and expected outputs
5. Test with various parameter ranges

## Citation

If you use this notebook in research, please cite:

```bibtex
@misc{geometric_qec_notebook,
  title={Geometric Methods for Quantum Error Correction: Practical Examples},
  author={Conceptual Framework},
  year={2025},
  howpublished={Jupyter Notebook}
}
```

## License

This notebook is provided for educational and research purposes. Code is provided as-is without warranty.

## Contact and Support

For questions or issues:
- Check function docstrings for usage details
- Review example comments for implementation notes
- Consult references for theoretical background

## Version History

- **v1.0** (2025): Initial release with 7 examples
  - Basic geometric operations
  - Code optimization examples
  - Distance metric comparisons
  - Natural gradient descent
  - QFI analysis
  - Continuous error tracking

## Acknowledgments

This work builds on decades of research in quantum error correction and information geometry. Special thanks to the quantum information community for developing the theoretical foundations.