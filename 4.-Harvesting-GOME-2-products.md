The GOME-2 harvester harvests products from the following GOME-2 coverages:
1. GOME2_O3
2. GOME2_NO2
3. GOME2_TropNO2
4. GOME2_SO2
5. GOME2_SO2mass

Unlike other harvesters, the GOME-2 harvester only makes requests to verify that a product exists. It programmatically creates datasets and resources for products that do exist within the specified date range.

### <a name="gome2-settings"></a>GOME-2 Settings
The GOME-2 harvester has two required and one optional setting.
1. `start_date` (required) determines the date on which the harvesting begins. It must be in the format `YYY-MM-DD` or the string `"YESTERDAY"`. If you want to harvest from the earliest product onwards, use `2007-01-04`. If you will be harvesting on a daily basis, use `"YESTERDAY"`
2. `end_date` (required) determines the date on which the harvesting ends. It must be in the format `YYY-MM-DD` or the string `"TODAY"`. It is exclusive, i.e., if the end date is `2017-03-2`, then products will be harvested up to _and including_ 2017-03-01 and no products from 2017-03-02 will be included. For daily harvesting use `"TODAY"`.
3. `make_private` (optional) determines whether the datasets created by the harvester will be private or public. The default is `false`, i.e., by default, all datasets created by the harvester will be public.

#### Example of GOME-2 settings
```
{
    "start_date": "2017-03-01",
    "end_date": "2017-03-02",
    "make_private": false
}
```

or

```
{
    "start_date": "YESTERDAY",
    "end_date": "TODAY",
    "make_private": false
}
```
### <a name="running-gome2"></a>Running a GOME-2 harvester
1. Add `gome2` to the list of plugins in your .ini file.
2. Create a new harvester via the harvester interface.
3. The URL you enter does not matter--the GOME-2 harvester only makes requests to a predetermined set of URLs. Select `GOME2` from the list of harvesters.
4. Add a config as described above.
5. Select a frequency from the frequencey options. If you want to use a cron job (recommended) to run the harvester, select `Manual`.