PSHA earthquake sources commonly include crustal faults, grid or area sources, and subduction-zone megathrusts and intraslab earthquakes. The broad categories named here reflect the source makeup historically included in the NSHMP.

#### Source File Structure
An earthquake source model, or [Forecast] (/pmpowers-usgs/nshmp-sha/blob/master/src/org/opensha/eq/forecast/Forecast.java), is specified using XML files grouped in folders by _source type_. The currently allowed source types are: `[Fault, Grid, Interface, Slab, Cluster]`. One level of nested folders is permitted to facilitate logical _source groups_ and the use of different ground motion models (GMM). Every _source type_ and _source group_ that contains source data must also contain a `gmm.xml` file that specifies the (GMMs) to be used with the sources contained therein. Exception: if a _source group_ does not contain `gmm.xml`, there must be a `gmm.xml` in the parent _source type_ folder.

###### Example:
```
/ModelDirectory
    /Fault                         <------- source type
        faultSources1.xml
        faultSources2.xml
        ...
        gmm.xml
        /FaultGroup                <------- source group
            otherFaultSources.xml
            gmm.xml
    /Grid
        gridSources.xml
        ...
        gmm.xml                    <--- uses parent gmm --
        /GridGroup1                                      |
            otherGridSources.xml                    ------
        /GridGroup2
            otherGridSources.xml
            gmm.xml
    ...    
```


### Source File Description

ultra-explicit (no defaults or substitutions) all attributes required
Magnitude-frequency distributions (MFDs)

#### Fault Sources
Fault sources are 

#### Grid Sources
```XML
<GridSource reference="source file" weight="0.5 (optional)">
    <!-- how to deal with split depths -->
    <!-- fixed strike sources -->
    <!-- default MFD -->
    <!-- any attribute of default may be overriden by Node -->
    <!-- a, b, or mMax supplied per node overrides -->
    <!-- focal mech wts -->

    <!-- Defaults can specify more than one type of MFD, however, Nodes must then specify
         type that they reference -->
         <!-- default MFDs do not require a-value; throw error if not supplied by node -->
    <Defaults>
        <MagFreqDist type="GR" a="1.0" b="1.0" mMin="5.0" mMax="7.0" dMag="0.1" weight="1.0"/>
        <SourceParams depthMap="6.5" depths="[5.0, 1.0]" strike="-47.0" weightMag="0.0"
            mechs="STRIKE_SLIP:1.0,NORMAL:0.0,REVERSE:0.0"/>
    </Defaults>
    <Nodes>
        <Node a="1.0" b="1.0" mMin="5.0" mMax="7.2">lon,lat,depth</Node>
        <Node a="1.0" b="1.0" mMin="5.0" mMax="7.1">lon,lat,depth</Node>
        <Node a="1.0" b="1.0" mMin="5.0" mMax="6.8">lon,lat,depth</Node>
        <Node a="1.0" b="1.0" mMin="5.0" mMax="7.1">lon,lat,depth</Node>
        ...
    </Nodes>
    

    <!-- for indexed fault sources (UC3 fault system solutions) -->
    <Defaults>
        <MagFreqDist type="INCR" mags="[5.05,5.15,5.25, ... ,7.85]" rates="[1.0,1.0,1.0, ...]" />
    </Defaults>
    <Nodes>
        <Node rates="[1.0e-2, 0.9e-2, 0.8e-2, ...]">lon,lat,depth</Node>
        <Node rates="[1.0e-2, 0.9e-2, 0.8e-2, ...]">lon,lat,depth</Node>
        <Node rates="[1.0e-2, 0.9e-2, 0.8e-2, ...]">lon,lat,depth</Node>
        <Node rates="[1.0e-2, 0.9e-2, 0.8e-2, ...]">lon,lat,depth</Node>
        ...
    </Nodes>
    <MagFreqDist type="INCR" wt="0.25" mags="[5.0,5.1,5.2, ...]" rates="[1.0e-2, 0.9e-2, 0.8e-2, ...]" />
</GridSource>
