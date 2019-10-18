The EBAS-NILU harvester collects products from the following collections:
- EBAS NILU Data Archive

### <a name="ebasnilu-settings"></a>EBAS-NILU Settings
The EBAS-NILU harvester has configuration as:
1. `start_date`: (optional, datetime string, if the harvester is new, or from the ingestion date of the most recently harvested product if it has been run before) determines the start of the date range for harvester queries. Example: "start_date": "2018-01-16T10:30:00Z". Note that the entire datetime string is required. `2018-01-01` is not valid. 
2. `end_date`: (optional, datetime string, default is "NOW") determines the end of the date range for harvester queries. Example: "end_date": "2018-01-16T11:00:00Z". Note that the entire datetime string is required. `2018-01-01` is not valid.
4. `timeout`: (optional, integer, defaults to 10) determines the number of seconds to wait before timing out a request.
5. `make_private` (optional) determines whether the datasets created by the harvester will be private or public. The default is `false`, i.e., by default, all datasets created by the harvester will be public.

#### Examples of EBAS-NILU settings
```
{
"start_date": "2017-01-01T00:00:00Z",
"timeout": 4,
"make_private": false
}
```

### <a name="running-ebasnilu"></a>Running a EBAS-NILU harvester
1. Add `ebas` to the list of plugins in your .ini file.
2. Create a new harvester via the harvester interface.
3. Select `EBAS Harvester` from the list of harvesters.
4. Add a config as described above.
5. Select `Manual` from the frequency options. 