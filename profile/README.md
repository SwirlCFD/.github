<img src="https://raw.githubusercontent.com/SwirlCFD/SwirlCFD-Core/master/docs/logo.svg" alt="The logo of SwirlCFD: a swirl drawn by the cells of a grid" width="140" align="right">

# SwirlCFD

SwirlCFD solves incompressible flow in 2D and 3D on structured grids, in Julia, with heat transfer,
turbulence and flows of two fluids. The project has three parts:

| | |
|---|---|
| [SwirlCFD-Core](https://github.com/SwirlCFD/SwirlCFD-Core) | the solver, a Julia package, with its [documentation](https://swirlcfd.github.io/SwirlCFD-Core/dev/) |
| [SwirlCFD-equations](https://github.com/SwirlCFD/SwirlCFD-equations) | the app: the equations and the Julia script of a flow you pick, and a gallery of results, [in the browser](https://swirlcfd.github.io/SwirlCFD-equations/) |
| [SwirlCFD-Verification](https://github.com/SwirlCFD/SwirlCFD-Verification) | the evidence: orders of accuracy, and 23 flows against theory, experiments and other codes |

To start, [try the app](https://swirlcfd.github.io/SwirlCFD-equations/), or install the solver in Julia 1.10 or
later:

```julia
using Pkg
Pkg.add(url = "https://github.com/SwirlCFD/SwirlCFD-Core")

using SwirlCFD
s = simulate(LidDrivenCavity(Re = 1000.0), MAC2(64), RK3CN(); tol = 1e-6)
```

The [user guide](https://github.com/SwirlCFD/SwirlCFD-Core/blob/master/docs/pages/user_guide.md) goes on from there. Questions and
bug reports are welcome as [issues of the solver](https://github.com/SwirlCFD/SwirlCFD-Core/issues) or
[of the app](https://github.com/SwirlCFD/SwirlCFD-equations/issues). The solver and its
verification are under the MIT licence, the app under the GNU GPL, version 3.
