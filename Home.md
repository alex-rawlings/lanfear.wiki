<p align="center">
  <img src="https://github.com/alex-rawlings/lanfear/blob/main/logo/lanfear.png" alt="Logo" width="400">
</p>

LANFEAR is an orbit analysis software package for galaxy simulations: SCF/disc potentials, MPI-parallel orbit
integration, frequency analysis, and both deterministic and probabilistic orbit classification.

See the project [README](https://github.com/alex-rawlings/lanfear) for build instructions. Detailed API can be found in the sidebar.

Conventionally, the package is imported as `import lanfear as lf`.
It is divided into four main steps:

1. Load the system through the `ParticleSystem` interface.
2. Construct an analytical representation of the potential.
3. _Independently_ integrate the orbits of the chosen particles in the potential.
4. Classification of orbits using resonances into an orbital class, which has different hierarchy levels.

<table>
  <thead>
    <tr>
      <th>Level</th>
      <th>0</th>
      <th>1</th>
      <th>2</th>
      <th>3</th>
    </tr>
  </thead>
  <tbody>
    <!-- tube_level -->
    <tr>
      <td rowspan="5"><b>tube_level</b></td>
      <td rowspan="5"><code>tube</code></td>
      <td><code>short_axis_tube</code></td>
      <td><code>short_axis_tube</code></td>
      <td><code>prograde_</code> / <code>retrograde_</code> / <i>(no sense)</i></td>
    </tr>
    <tr>
      <td rowspan="2"><code>long_axis_tube</code></td>
      <td><code>inner_long_axis_tube</code></td>
      <td><code>prograde_</code> / <code>retrograde_</code> / <i>(no sense)</i></td>
    </tr>
    <tr>
      <td><code>outer_long_axis_tube</code></td>
      <td><code>prograde_</code> / <code>retrograde_</code> / <i>(no sense)</i></td>
    </tr>
    <tr>
      <td><code>intermediate_axis_tube</code></td>
      <td><code>intermediate_axis_tube</code></td>
      <td><code>prograde_</code> / <code>retrograde_</code> / <i>(no sense)</i></td>
    </tr>
    <tr>
      <td><code>rosette</code></td>
      <td><code>rosette</code></td>
      <td><code>prograde_</code> / <code>retrograde_</code> / <i>(no sense)</i></td>
    </tr>

    <!-- box_level -->
    <tr>
      <td rowspan="2"><b>box_level</b></td>
      <td rowspan="2"><code>box</code></td>
      <td><code>pibox</code></td>
      <td colspan="2"><code>pibox</code></td>
    </tr>
    <tr>
      <td><code>boxlet</code></td>
      <td colspan="2"><code>banana</code>, <code>fish</code>, <code>pretzel</code>, <code>planar_boxlet</code>, <code>spatial_boxlet</code></td>
    </tr>

    <!-- pattern_level -->
    <tr>
      <td><b>pattern_level</b></td>
      <td><code>pattern</code></td>
      <td colspan="3"><code>x1</code>, <code>x2</code>, <code>x4</code>, <code>olr</code>, <code>ultraharmonic</code>, <code>corotation_trapped</code>, <code>pattern_locked</code>, <code>librating</code></td>
    </tr>

    <!-- always -->
    <tr>
      <td><i>(always)</i></td>
      <td colspan="4"><code>irregular</code>, <code>unclassified</code>, <code>other</code></td>
    </tr>
  </tbody>
</table>


For full usage workflow, see the [usage](https://github.com/alex-rawlings/lanfear/wiki/usage) page in the sidebar.