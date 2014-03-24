PSHA earthquake sources commonly include in varying amounts crustal faults, grid or area sources, and subduction-zone megathrusts. The broad categories named here reflect the source makeup historically included in the NSHMP.

## Earthquake Model
An earthquake model, hereafter called a `Forecast`, is specified using XML files grouped in folders named by source type. The currently allowed source types are: `[Fault, Grid, Interface, Slab, Cluster]`. Every source folder also contains an XML file named `gmm.xml` that specifies the ground motion models (GMMs) to be used with the sources contained therein.

### File Structure
For example:

```
/modelDirectory
    /Fault
        faultSources1.xml
        faultSources2.xml
        ...
        gmm.xml
    /Grid
        gridSources
        ...
        gmm.xml
```

### Source Type XML
Magnitude-frequency distributions (MFDs)

#### Fault Sources
Fault sources are 