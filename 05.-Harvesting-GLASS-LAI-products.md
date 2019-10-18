The GLASS LAI harvester harvests products from the following collections:

- LAI_1KM_AVHRR_8DAYS_GL (from 1982 to 2015)
- LAI_1KM_MODIS_8DAYS_GL (from 2001 to 2015)

### <a name="glass-lai-settings"></a>GLASS LAI Settings
The GLASS LAI harvester has configuration as:
1. `sensor` to define if the harvester will collect products based on AVHRR (`avhrr`) or MODIS (`modis`).
6. `make_private` (optional) determines whether the datasets created by the harvester will be private or public. The default is `false`, i.e., by default, all datasets created by the harvester will be public.

#### Examples of GLASS LAI settings
```
{
"sensor":"avhrr",
"make_private":false
}
```
```
{
"sensor":"modis",
"make_private":false
}
```

### <a name="running-glass-lai"></a>Running a GLASS LAI harvester
1. Add `glass_lai` to the list of plugins in your .ini file.
2. Create a new harvester via the harvester interface.
3. Select `GLASS LAI Harvester` from the list of harvesters.
4. Add a config as described above.
5. Select `Manual` from the frequency options. The harvester only needs to run twice (with two different configurations).
6. Run the harvester. It will programmatically create datasets.

## <a name="harvesting-static-ebvs"></a>Harvesting static EBVs
The static EBVs harvester harvests products from the following collections:

- TREE_SPECIES_DISTRIBUTION_HABITAT_SUITABILITY
- FLOOD_HAZARD_EU_GL
- RSP_AVHRR_1KM_ANNUAL_USA
- EMODIS_PHENOLOGY_250M_ANNUAL_USA

### <a name="static-ebvs-settings"></a>Static EBVs Settings
The Static EBVs harvester has configuration as:
1. `make_private` (optional) determines whether the datasets created by the harvester will be private or public. The default is `false`, i.e., by default, all datasets created by the harvester will be public.

#### Examples of GLASS LAI settings
```
{
"make_private":false
}
```

### <a name="running-static-ebvs"></a>Running a static EBVs harvester
1. Add `ebvs` to the list of plugins in your .ini file.
2. Create a new harvester via the harvester interface.
3. Select `EBVs` from the list of harvesters.
4. Add a config as described above.
5. Select `Manual` from the frequency options. The harvester only needs to run once because the datasets are static.