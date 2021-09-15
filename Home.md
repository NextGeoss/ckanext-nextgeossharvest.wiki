Welcome to the ckanext-nextgeossharvest wiki!

This wiki contains information about the way harvesters work, how to write a new harvester, contribute code to the repository etc.
https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/22.-Harvesting-NOA-GeObservatory-products
## <a name="developed"></a>NextGEOSS Harvesters
The following harvesters have been developed in the scope of NextGEOSS:

- [Sentinel Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/01.-Harvesting-Sentinel-products)
- [CMEMS Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/02.-Harvesting-CMEMS-products)
- [GOME 2 Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/03.-Harvesting-GOME-2-products)
- [PROBA-V Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/04.-Harvesting-PROBA-V-products)
- [JRC EBVs Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/05.-Harvesting-JRC-EBVs-products)
- [Plan4All Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/06.-Harvesting-Plan4All-products)
- [MODIS Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/07.-Harvesting-MODIS-products)
- [GDACS Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/08.-Harvesting-GDACS-Average-Flood-products)
- [Deimos-2 Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/09.-Harvesting-DEIMOS-2-products)
- [EBAS-NILU Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/10.-Harvesting-EBAS-NILU-products)
- [SIMOcean Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/11.-Harvesting-SIMOcean-products)
- [EPOS-SAT Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/12.-Harvesting-EPOS-Sat-products)
- [Food Security Pilot Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/13.-Harvesting-Food-Security-pilot-outputs)
- [VITO CGS S1 Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/14.-Harvesting-VITO-CGS-S1-products)
- [Cold Regions Pilot Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/15.-Harvesting-Cold-Regions-pilot-outputs)
- [USGS Landsat-8 Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/16.-Harvesting-Landsat-8-products)
- [SCENT Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/17.-Harvesting-SCENT-products)
- [NRF/SAEON Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/18.-Harvesting-NRF-SAEON-products)
- [SATCEN-BETTER Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/19.-Harvesting-SATCEN-BETTER-products)
- [NOA Ground Segment Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/20.-Harvesting-NOA-Ground-Segment-products)
- [MELOA Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/21.-Harvesting-MELOA-products)
- [NOA GeObservatory Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/22.-Harvesting-NOA-GeObservatory-products)
- [OSCAR/Surface Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/23.-Harvesting-OSCAR-Surface-products)
- [FSSCAT Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/24.-Harvesting-FSSCAT-products)
- [VITO Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/25.-Harvesting-VITO-products)
- [NOA Epidemics Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/26.-Harvesting-NOA-Epidemics-products)
- [Landsaf Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/27.-Harvesting-Landsaf-products)
- [Energy Data Harvester](https://github.com/NextGeoss/ckanext-nextgeossharvest/wiki/28.-Harvesting-Energy-Data-(World-Bank))

## <a name="develop"></a>Developing new harvesters
### <a name="basicworkflow"></a>The basic harvester workflow
The basic harvester workflow is divided into three stages. Each stage has a related method, and each method must be included in the harvester plugin.

The three methods are:
1. `gather_stage()`
2. `fetch_stage()`
3. `import_stage()`

While the `fetch_stage()` method _must_ be included, it may be the case that the harvester does not require a fetch stage (for instance, if the source is an OpenSearch service, then the search results in the gather stage may already include the necessary content, so there's no need to fetch it again. In those cases, the `fetch_stage()` method will still be implemented, but it will just return `True`. The `gather_stage()` and `import_stage()` methods, however, will always include some amount of code, as they will always be used.
#### <a name="gather_stage"></a>gather_stage
To simplify things, the gather stage is used to create a list of datasets that will be created or updated in the final import stage. That's really all it's for. It is not meant for parsing content into dictionaries for creating or updating datasets (that occurs in the import stage). It also isn't meant for acquiring or storing raw content that will be parsed later (that occurs in the fetch stage)—with certain exceptions, like OpenSearch services, where the content is already provided in the initial search results.

The `gather_stage()` method returns a `list` of harvest object IDs, which the harvester will use for the next two stages. The IDs are generated by creating harvest objects for each dataset that should be created or updated. If the necessary content is already provided, it can be stored in the harvest object's `.content` attribute as a `str`. You can also create harvest object extras--ad hoc harvest object attributes--to store information like the status of the dataset (e.g., new or change), or to keep track of other information _about_ the harvest object or the dataset that will be created/updated. However, the harvest object extras are not intended to store things like the key/value pairs that will later be used to create the package dictionary for creating/updating the dataset. 1) The gather stage is not the time to perform such parsing and 2) since the raw content can be saved in the `.content` attribute, it is easier to just skip the intermediate step and create the package dictionary in the import stage.

The gather stage may proceed quickly because it does not require querying the source for each individual dataset. The goal is not to aquire the content in this stage—just to get a list of the datasets for which content is required. If individual source queries are necessary, they will be performed in the fetch stage.

During the gather stage, the `gather_stage()` method will be called once.

#### <a name="fetch_stage"></a>fetch_stage
During the fetch stage, the `fetch_stage()` method will be called for each harvest object/dataset in the list created during the gather stage.

The purpose of the fetch stage is to get the content necessary for creating or updating the dataset in the import stage. The raw content can be stored as a `str` in the harvest object's `.content` attribute.

As in the gather stage, the harvest object extras should only be used to store information about the harvest object.

The fetch stage is the time to make individual queries to the source. If that's not necessary (e.g., the source is an OpenSearch service), then `fetch_stage()` should just return `True`.

#### <a name="import_stage"></a>import_stage
During the import stage, the `import_stage()` method will be called for each harvest object/dataset in the list created during the gather stage except for those that raised exceptions during the fetch stage. In other words, the `import_stage()` method is called for every harvest object/dataset that has `.content`.

The purpose of the import stage is to parse the content and use it, as well as any additional context or information provided by the harvest object extras, to create or update a dataset.

### <a name="opensearchexample"></a>Example of an OpenSearch-based harvester
See the [OpenSearchExample harvester skeleton](https://github.com/NextGeoss/ckanext-nextgeossharvest/blob/master/ckanext/nextgeossharvest/harvesters/opensearch_example.py) for an example of how to use the libraries in this repository to build an OpenSearch-based harvester. There are detailed comments in the code, which can be copied as the starting point of a new harvester. If your harvester will not use an OpenSearch source, you'll also need to modify the `gather_stage` and possibly the `fetch_stage` methods, but the `import_stage` will remain the same.

## <a name="itag"></a>iTag
The iTag "harvester (`ITageEnricher`) is better described as a metaharvester. It uses the harvester infrastructure to add new tags and metadata to existing datasets. It is completely separate from the other harvesters, meaning: if you want to harvest Sentinel products, you'll use one of the Sentinel harvesters. If you want to enrich Sentinel datasets, you'll use an instance of `ITagEnricher`. But you'll use them separately, and they won't interact with eachother at all.

### <a name="itagprocess"></a>How ITagEnricher works
During the gather stage, it queries the CKAN instance itself to get a list of existing datasets that 1) have the `spatial` extra and 2) have not yet been updated by the ITageEnricher. Based on this list, it then creates harvest objects. This stage might be described as self-harvesting.

During the fetch stage, it queries an iTag instance using the coordinates from each dataset's `spatial` extra and then stores the response from iTag as `.content`, which will be used in the import stage. As long as iTag returns a valid response, the dataset moves on to the import stage—in other words, all that matters is that the query succeeded, not whether the iTag was able to find tags for a particular footprint. See below for an explanation.

During the import stage, it parses the iTag response to extract any additional tags and/or metadata. Regardless of whether any additional tags or metadata are found, the extra `itag: tagged` will be added to the dataset. This extra is used in the gather stage to filter out datasets for which successful iTag queries have been made.

### <a name="setupitag"></a> Setting up ITagEnricher
To set it up, create a new harvester source (we'll call ours "iTag Enricher" for the sake of example). Select `manual` for the update frequency. Select an organization (currently required—the metaharvester will only act on datasets that belong to that organization).

There are three configuration options:
1. `base_url`: **(required, string)** determines the base URL to use when querying your iTag instance.
2. `timeout`: (integer, defaults to 5) determines the number of seconds before a request times out.
3. `datasets_per_job`: (integer, defaults to 10) determines the maximum number of datasets per job.

Once you've created the harvester source, create the cron job below, using the name or ID of the source you just created:
`* * * * * paster --plugin=ckanext-harvest harvester job {name or id of harvest source} -c {path to CKAN config}`
The cron job will continually attempt to create a new harvest job. If there already is a running job for the source, the attempt will simply fail (this is the intended behaviour). If there is no running job, then a new job will be created, which will then be run by the `harvester run` cron job that you should already have set up. The metaharvester will then make a list of all the datasets that should be enriched with iTag, but which have not yet been enriched, and then try to enrich them.

### <a name="handlingitagerrors"></a>Handling iTag errors
If a query to iTag fails, 1) it will be reported in the error report for the respective job and 2) the metaharvester will automatically try to enrich that dataset the next time it runs. No additional logs or tracking are required--as long as a dataset hasn't been tagged, and should be tagged, it will be added to the list each time a job is created. Once a dataset has been tagged (or it has been determined that there are no tags that can be added to it), it will no longer appear on the list of datasets that should be tagged.

Currently, ITagEnricher only creates a list of max. 1,000 datasets for each job. This limit is intended to speed up the rate at which jobs are completed (and feedback on performance is available). Since a new job will be created as soon as the current one is marked `Finished`, this behaviour does not slow down the pace of tagging.

Sentinel-3 datasets have complex polygons that seem to cause iTag to timeout more often than it does when processesing requests related to other datasets, so Sentinel-3 datasets are currently filtered out of the list of datasets that need to be tagged.

In general, requests to iTag seem to timeout rather often, so it may be necessary to experiment with rate limiting. It may also be necessary to set up a more robust infrastructure for the iTag instance.

## <a name="tests"></a>Testing testing testing
All harvesters should have tests that actually run the harvester, from start to finish, more than once. Such tests verify that the harvester will work as intended in production. The `requests_mock` library allows us to easily mock the content returned by real requests to real URLs, so we can save the XML returned by OpenSearch interfaces, etc. and re-use it when testing. We can then write tests that verify 1) that the harvester starts, runs, finishes, and runs again (e.g., there are no errors that cause it to hang), 2) that it behaves as expected (e.g., it only updates datasets when a specific flag is set, or it restarts from a specific date following a failed request), and 3) that the datasets it creates or updates have exactly the metadata that we want them to have.

See `TestESAHarvester().test_harvester()` for an example of how to run a harvester in a testing environment with mocked requests that return real XML.

The test itself needs to be refined. Some of the blocks should be helper functions or fixtures. But the method itself contains all the necessary components of full test of harvester functionality: create a harvester with a given config, run it to completion under different conditions, and verify that the results are as expected.

The same structure can be used for our other harvesters (with different mocked requests, of course, and with different expected results).

Using the same structure, we can also add tests that verify that the metadata of the datasets that are created also match the expected/intended results.

## <a name="cron"></a>Suggested cron jobs
```
* * * * * paster --plugin=ckanext-harvest harvester run -c /srv/app/production.ini >> /var/log/cron.log 2>&1
* * * * * paster --plugin=ckanext-harvest harvester job itag-sentinel -c /srv/app/production.ini >> /var/log/cron.log 2>&1
* * * * * paster --plugin=ckanext-harvest harvester job code-de-sentinel -c /srv/app/production.ini >> /var/log/cron.log 2>&1
* * * * * paster --plugin=ckanext-harvest harvester job noa-sentinel -c /srv/app/production.ini >> /var/log/cron.log 2>&1
* * * * * paster --plugin=ckanext-harvest harvester job scihub-sentinel -c /srv/app/production.ini >> /var/log/cron.log 2>&1
```

## <a name="logs"></a>Logs
Both the ESA harvester and the iTag metadata harvester can optionally log the status codes and response times of the sources or services that they query. If you want to log the response times and status codes of requests to harvest sources and/or your iTag service, you must include `ckanext.nextgeossharvest.provider_log_dir=/path/to/your/logs` in your `.ini` file. The log entries will look like this: `INFO | esa_scihub   | 2018-03-08 14:17:04.474262 | 200 | 2.885231s` (the second field will always be 12 characters and will be padded if necessary).

The data provider log file is called `dataproviders_info.log`. The iTag service provider log is called `itag_uptime.log`