# awes-openfoam

OpenFOAM 3D CFD simulation of an airborne wind energy system (AWES) — a rigid kite/wing flying crosswind patterns while tethered to a ground station. The simulation uses **6DoF rigid body motion** with **overset (Chimera) mesh** technique via `overPimpleDyMFoam`.

---

## Table of Contents

1. [Project Description](#project-description)
2. [Physical Setup](#physical-setup)
3. [Directory Structure](#directory-structure)
4. [Prerequisites](#prerequisites)
5. [How to Run](#how-to-run)
6. [Visualizing Results in ParaView](#visualizing-results-in-paraview)
7. [Modifying Key Parameters](#modifying-key-parameters)
8. [Mesh Generation Explanation](#mesh-generation-explanation)
9. [Troubleshooting](#troubleshooting)
10. [References](#references)

---

## Project Description

This case models a rigid rectangular kite wing operating as an airborne wind energy (AWE) system. The kite is tethered to a ground station and can fly crosswind patterns to generate lift forces that drive a ground-based generator. The simulation captures:

- **Aerodynamic forces** on the kite using RANS turbulence modeling (k-ω SST)
- **6DoF rigid body dynamics** — the kite translates and rotates freely in response to aerodynamic and tether forces
- **Tether force** modeled as a linear spring-damper restraint anchored at the ground
- **Large mesh deformation** via the overset (Chimera) technique, which avoids re-meshing during motion

---

## Physical Setup

| Parameter | Value |
|---|---|
| Kite type | Rigid rectangular wing |
| Wingspan | 3 m (y-direction) |
| Chord length | 0.5 m (x-direction) |
| Thickness | 0.05 m (z-direction) |
| Kite mass | 20 kg |
| Tether length (natural) | 100 m |
| Tether stiffness | 5000 N/m |
| Tether damping | 50 Ns/m |
| Wind speed (freestream) | 10 m/s (+x direction) |
| Operating altitude | ~100 m |
| Air density | 1.225 kg/m³ |
| Kinematic viscosity | 1.5×10⁻⁵ m²/s |
| Turbulence intensity | 5% |
| Turbulence model | k-ω SST (RANS) |
| Solver | overPimpleDyMFoam |

**Moments of inertia** (solid rectangular box approximation):

| Axis | Formula | Value |
|---|---|---|
| Ixx (roll, about x) | m/12 × (W² + H²) | 15.004 kg·m² |
| Iyy (pitch, about y) | m/12 × (L² + H²) | 0.421 kg·m² |
| Izz (yaw, about z) | m/12 × (L² + W²) | 15.417 kg·m² |

Where L=0.5 m (chord), W=3 m (span), H=0.05 m (thickness), m=20 kg.

**Turbulence initial conditions** (5% intensity, U=10 m/s, chord-based length scale):

| Quantity | Formula | Value |
|---|---|---|
| k | 1.5 × (TI × U)² | 0.375 m²/s² |
| ω | √k / (Cμ^0.25 × Lₜ) | 32 s⁻¹ |
| νt | Cμ × k / ω | ~1.055×10⁻³ m²/s |

---

## Directory Structure

```
awes-openfoam/
├── 0/                          # Initial and boundary conditions
│   ├── U                       # Velocity field (freestream 10 m/s in x)
│   ├── p                       # Pressure field (kinematic, p/rho)
│   ├── nut                     # Turbulent kinematic viscosity
│   ├── k                       # Turbulent kinetic energy
│   ├── omega                   # Specific dissipation rate
│   ├── pointDisplacement       # Point displacement for mesh motion
│   ├── zoneID                  # Overset zone identification (0=background, 1=component)
│   └── cellTypes               # Overset cell type (calculated/interpolated/hole)
│
├── constant/
│   ├── dynamicMeshDict         # 6DoF motion + overset mesh configuration
│   ├── transportProperties     # Newtonian fluid, nu = 1.5e-5 m²/s
│   ├── turbulenceProperties    # RAS, k-omega SST model
│   └── triSurface/
│       └── kite.stl            # ASCII STL of rectangular kite wing
│
├── system/
│   ├── controlDict             # Solver settings, end time, write intervals, function objects
│   ├── fvSchemes               # Discretisation schemes (2nd order, overset interpolation)
│   ├── fvSolution              # Linear solvers, PIMPLE settings
│   ├── decomposeParDict        # Scotch decomposition for 4 processors
│   ├── blockMeshDict           # Background mesh: x(-200,300) y(-200,200) z(-50,250)
│   ├── snappyHexMeshDict       # Refinement around kite STL (levels 3-5)
│   ├── setFieldsDict           # Set zoneID values per mesh zone
│   ├── topoSetDict             # Define cell sets/zones for overset
│   └── component/
│       └── blockMeshDict       # Component (kite) mesh: 6m×4m×4m box at origin
│
├── Allrun                      # Complete simulation run script
├── Allclean                    # Cleanup script
└── README.md                   # This file
```

---

## Prerequisites

### Software Requirements

- **OpenFOAM v2312 or later** (ESI/OpenCFD version)
  - Must include `overPimpleDyMFoam` solver
  - Must include `dynamicOversetFvMesh` library
  - Download: https://www.openfoam.com/download/

- **ParaView** (for visualization)
  - Recommended: ParaView 5.11 or later
  - Install: `sudo apt install paraview` or download from https://www.paraview.org/

### System Requirements

| Mode | Minimum | Recommended |
|---|---|---|
| Serial | 8 GB RAM, 4 cores | 16 GB RAM, 8 cores |
| Parallel (4 procs) | 16 GB RAM, 4 cores | 32 GB RAM, 8+ cores |
| Disk space | ~5 GB | ~20 GB |

### Installation (Ubuntu/Debian)

```bash
# Install OpenFOAM v2312 (ESI/OpenCFD)
curl -s https://dl.openfoam.com/add-debian-repo.sh | sudo bash
sudo apt install openfoam2312

# Source the environment (add to ~/.bashrc for permanent activation)
source /usr/lib/openfoam/openfoam2312/etc/bashrc
```

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/petercaly/awes-openfoam.git
cd awes-openfoam
```

### 2. Source OpenFOAM environment

```bash
source /usr/lib/openfoam/openfoam2312/etc/bashrc
```

### 3. Run the simulation (serial)

```bash
./Allrun
```

### 4. Run in parallel (4 processors, recommended)

```bash
./Allrun -parallel
```

To use a different number of processors, edit `system/decomposeParDict` (change `numberOfSubdomains`) and run:

```bash
./Allrun -parallel -np=8
```

### 5. What Allrun does step-by-step

1. **Generates background mesh** (`blockMesh`) — large computational domain
2. **Generates component mesh** (`blockMesh` + `snappyHexMesh`) — refined mesh around kite
3. **Extracts surface features** (`surfaceFeatureExtract`) — for snap quality
4. **Refines component mesh** (`snappyHexMesh`) — levels 3-5 near kite, boundary layers
5. **Merges meshes** (`mergeMeshes`) — combines background and component, translates component to (0,0,100)
6. **Creates cell zones** (`topoSet`) — defines background and component zones
7. **Sets zoneID field** (`setFields`) — marks cells with zone identifiers
8. **Checks mesh quality** (`checkMesh`) — validates mesh before simulation
9. **Runs solver** (`overPimpleDyMFoam`) — time-marching simulation

### 6. Monitor progress

```bash
tail -f log.overPimpleDyMFoam
```

Look for Courant number, continuity errors, and 6DoF motion output.

---

## Visualizing Results in ParaView

### Quick start

```bash
# Create ParaView case file
touch case.foam

# Launch ParaView
paraview case.foam &
```

### Step-by-step in ParaView

1. **Open** `case.foam` in ParaView (File → Open)
2. Click **Apply** to load the mesh
3. In the **Properties** panel, select fields to display (U, p, k, etc.)
4. Use **Play** button to animate the simulation
5. **Coloring**: Choose field from dropdown (e.g., `U` → Magnitude)

### Useful visualizations

| What to show | How to do it |
|---|---|
| Velocity field | Color by `U` magnitude |
| Pressure distribution | Color by `p` |
| Kite trajectory | Use **Plot Over Time** on probe at (0,0,100) |
| Vortices | Apply **Q-criterion** filter |
| Streamlines | Use **Stream Tracer** filter |
| Force coefficients | Plot `postProcessing/forceCoeffs/*/coefficient.dat` |

### 6DoF motion output

The kite position and orientation are written to:
```
postProcessing/sixDoFRigidBodyState/0/
```

Force coefficients are in:
```
postProcessing/forceCoeffs/0/coefficient.dat
```

---

## Modifying Key Parameters

### Wind speed

Edit `0/U`:
```cpp
internalField   uniform (15 0 0);   // Change 10 to your desired speed
// Update inlet boundary condition:
inlet { type fixedValue; value uniform (15 0 0); }
```

Also update turbulence values:
```cpp
// k = 1.5*(TI*U)^2, omega remains similar for same length scale
```

### Tether length and stiffness

Edit `constant/dynamicMeshDict`:
```cpp
tether
{
    restLength      150;    // New tether length [m]
    stiffness       8000;   // New stiffness [N/m]
    damping         80;     // New damping [Ns/m]
    refAttachmentPt (0 0 0); // Ground anchor
}
```

### Kite mass and inertia

Edit `constant/dynamicMeshDict`:
```cpp
mass            15;    // New kite mass [kg]
centreOfMass    (0 0 100);

// Recalculate moment of inertia for new mass:
// Ixx = m/12*(W^2+H^2), Iyy = m/12*(L^2+H^2), Izz = m/12*(L^2+W^2)
momentOfInertia (11.25 0.315 11.56);
```

### Initial kite position

Edit `constant/dynamicMeshDict` and the topoSetDict/setFieldsDict component zone bounds.

### Turbulence intensity

Edit `0/k` and `0/omega`:
```cpp
// For TI=10%, U=10 m/s:
// k = 1.5*(0.10*10)^2 = 1.5 m^2/s^2
internalField   uniform 1.5;
```

### Simulation time

Edit `system/controlDict`:
```cpp
endTime         20;             // Run for 20 seconds
writeInterval   1.0;            // Write every 1 second
```

### Parallel processing

Edit `system/decomposeParDict`:
```cpp
numberOfSubdomains  8;  // Use 8 processors
```

---

## Mesh Generation Explanation

### Background mesh (blockMesh)

The background mesh covers the full computational domain:
- **Extent**: x ∈ [-200, 300] m, y ∈ [-200, 200] m, z ∈ [-50, 250] m
- **Resolution**: 50×40×30 cells (coarse; refinement is handled by snappyHexMesh)
- **Inlet**: x = -200 m face (200 m upstream of kite)
- **Outlet**: x = 300 m face (300 m downstream)
- **Vertical extent**: from 50 m below ground to 250 m altitude

### Component mesh (snappyHexMesh)

The component mesh is a refined mesh block that moves with the kite:
- **Base block**: 6 m × 4 m × 4 m box centered at origin (kite local frame)
- **Outer boundary**: `overset` patch type — connects to background mesh
- **Refinement levels**: level 3 in wake, level 4-5 near kite surface
- **Boundary layers**: 4 layers on kite surface, expansion ratio 1.2
- The component block is **translated to z=100 m** during `mergeMeshes`

### Overset (Chimera) technique

The overset method allows the component mesh to move through the background:
1. Background cells near the component become **hole cells** (excluded from CFD)
2. Component cells near the background interface become **interpolation cells** (receive data from background)
3. The `oversetInterpolation` scheme uses **inverse distance weighting** for smooth interpolation
4. `zoneID` identifies which zone each cell belongs to (0=background, 1=component)

---

## Troubleshooting

### "overPimpleDyMFoam: command not found"
- OpenFOAM environment is not sourced. Run: `source /usr/lib/openfoam/openfoam2312/etc/bashrc`
- Check OpenFOAM version: `echo $WM_PROJECT_VERSION`

### Simulation diverges (Courant number > 1)
- Reduce time step: edit `system/controlDict` → `maxCo 0.5` or `deltaT 0.0005`
- Check mesh quality: `checkMesh` should show no errors

### "Cannot find file kite.stl"
- Ensure `constant/triSurface/kite.stl` exists
- Check the path in `system/snappyHexMeshDict` → `geometry` section

### Poor mesh quality from snappyHexMesh
- Reduce `maxNonOrtho` threshold in `meshQualityControls`
- Increase `nSmoothPatch` in `snapControls`
- Check that `locationInMesh` is outside the kite body

### Overset interpolation errors
- Verify `zoneID` field is correctly set (0 for background, 1 for component)
- Check that component mesh `overset` patch properly surrounds the kite region
- Increase `holeLayers` in `dynamicMeshDict` if holes are not properly detected

### Low force coefficients / unexpected kite motion
- Check that `rhoInf = 1.225` in `forceCoeffs` function object
- Verify reference area `Aref = 1.5 m²` (span × chord = 3 × 0.5)
- Check that centre of mass is at (0 0 100) in world coordinates

### Parallel decomposition errors
- Ensure `numberOfSubdomains` in `decomposeParDict` matches the `-np` argument
- Overset cases may require special decomposition — try `simple` method if `scotch` fails

### Memory issues
- Reduce mesh resolution: edit `blockMeshDict` cell counts
- Reduce snappyHexMesh refinement levels
- Use more processors: increase `numberOfSubdomains`

---

## References

### OpenFOAM Documentation
- [OpenFOAM v2312 Release Notes](https://www.openfoam.com/news/main-news/openfoam-v2312)
- [Overset Mesh User Guide](https://www.openfoam.com/documentation/guides/latest/doc/guide-meshing-overset.html)
- [6DoF Rigid Body Motion](https://www.openfoam.com/documentation/guides/latest/doc/guide-fv-motion-solver-6dof-rigid-body.html)
- [overPimpleDyMFoam tutorials](https://develop.openfoam.com/Development/openfoam/-/tree/master/tutorials/incompressible/overPimpleDyMFoam)

### Airborne Wind Energy
- Loyd, M.L. (1980). "Crosswind kite power." *Journal of Energy*, 4(3), 106-111.
- Schmehl, R. (Ed.) (2018). *Airborne Wind Energy: Advances in Technology Development and Research*. Springer.
- Fagiano, L., & Milanese, M. (2012). "Airborne wind energy: Basic concepts and physical foundations." *American Control Conference*.

### CFD Methods
- Noack, R.W. (2005). "SUGGAR: A general capability for moving body overset grid assembly." *AIAA Paper 2005-5117*.
- Menter, F.R. (1994). "Two-equation eddy-viscosity turbulence models for engineering applications." *AIAA Journal*, 32(8), 1598-1605.

