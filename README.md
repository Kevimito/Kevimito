# Geomodelling, stratigraphy and petrophysics

I am an oil and gas geologist working in geomodelling, forward stratigraphic modelling and petrophysics.
Here I build open, reproducible Python tools that show how these disciplines connect, from depositional process to reservoir model.

## Featured: carbonate platform growth under three sea-level histories

![Cross-sections of a synthetic carbonate platform under baseline, drowning and high-amplitude sea-level scenarios, each beside its relative sea-level curve](assets/carbonate-platform-scenarios.png)

*Output of `carbonate-sfm`, a 2D forward stratigraphic model written in Python. The platform keeps up with sea level in the baseline, drowns after a rapid 90 m rise, and sheds more sediment downslope when sea level oscillates strongly. All inputs are synthetic and uncalibrated.*

## Fields and projects

| Field | Project | Scope | Status |
| :--- | :--- | :--- | :--- |
| **Forward stratigraphic modelling** | `carbonate-sfm` | Carbonate production, sea level and downslope transport in 2D | First version built, release pending |
| **Sequence stratigraphy** | `sequence-stratigraphy` | Key surfaces, systems tracts and Wheeler diagrams | Planned |
| **Geomodelling and geostatistics** | `geomodelling-workflow` | Variograms, kriging, and facies and porosity simulation | Planned |
| **Petrophysics** | `petrophysics-app` | From a synthetic LAS file to shale volume, porosity, water saturation and net pay | Planned |

Links will be added as each project is released.

### One synthetic reservoir, four disciplines

The plan is for all four projects to share the same synthetic reservoir:

```mermaid
flowchart LR
    A["Forward model<br/>builds the stratigraphy"] --> B["Sequence stratigraphy<br/>interprets it"]
    B --> C["Petrophysics<br/>evaluates its wells"]
    C --> D["Geomodel<br/>reconstructs it"]
    D -. "compare with the known answer" .-> A
```

Because the original stratigraphy is known, each interpretation and model can be checked against it.

## Other projects

**`geo-games`** (planned): small games based on geological processes, such as controlling sea level to grow a carbonate platform.

## Tools

Python, NumPy, Matplotlib and Jupyter.

## Data policy

The projects listed here use only synthetic data and published methods. They contain no confidential field, well or company data.
