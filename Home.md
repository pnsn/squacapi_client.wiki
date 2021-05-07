### Requirements

Python 2.7 and 3.4+

### Installation via pip

```sh
pip install git+https://github.com/pnsn/squacapi_client.git@v1.1
```

### Import modules & initialize client
```py
#!/usr/bin/env python

import os

# Import modules
try:
    from squacapi_client.models.write_only_measurement_serializer \
    import WriteOnlyMeasurementSerializer
    from squacapi_client.pnsn_utilities \
    import get_client, make_channel_map, make_metric_map, perform_bulk_create
except Exception as e:
    print("Info: squacapi_client not available, cannot use --squac option")

try:
    USER = os.environ['SQUACAPI_USER']
    PASSWORD = os.environ['SQUACAPI_PASSWD']
except KeyError:
    sys.exit("Requires ENV vars SQUACAPI_USER, SQUACAPI_PASSWD")

# Initiate the client (Note: v1.1 requires HOST, v2 does not)
HOST = 'http:https://squacapi.pnsn.org'
squac_client = get_client(USER, PASSWORD, HOST)

```

### Metrics
```
# Example: retrieve all metrics
metrics = squac_client.v1_0_measurement_metrics_list()

# Get dictionary of metric_name to metric_id, e.g. {'hourly_min': 82, 'acc_spikes_gt_.34': 90...
metric_map = make_metric_map(metrics)

# Example: Using params to filter
metrics = squac_client.v1_0_measurement_metrics_list(name='hourly_min')
print(metrics)
```
```
[{'code': 'hourly_min',
 'created_at': datetime.datetime(2020, 6, 9, 22, 7, 13, 651106, tzinfo=tzutc()),
 'default_maxval': 1000000000.0,
 'default_minval': -1000000000.0,
 'description': 'Hourly minimum of raw data.',
 'id': 82,
 'name': 'hourly_min',
 'reference_url': 'https://github.com/pnsn/station_metrics/blob/master/station_metrics.md',
 'unit': 'counts',
 'updated_at': datetime.datetime(2020, 6, 9, 22, 7, 13, 651161, tzinfo=tzutc()),
 'url': 'https://squacapi.pnsn.org/v1.0/measurement/metrics/82/',
 'user_id': '5'}]
```

### Channels
```
# Example: retrieve all channels.  Note can take up to 30s.
channels = squac_client.v1_0_nslc_channels_list()

# Get dictionary of SCNL to channel_id, e.g. {'5473.HNE.NP.to': 7599, 'CFS.HNE.CI.01': 16189...
channel_map = make_channel_map(channels)

# Example: Using params to filter
channels = squac_client.v1_0_nslc_channels_list(network='uw', station='alki,hood')
print(channels)

# Example: Using all param types to get all ?HZ channels
# all_params = ['network', 'channel', 'chan_search', 'station', 'location', 'startafter', 'startbefore', 'endafter', 'endbefore', 'lat_min', 'lat_max', 'lon_min', 'lon_max']
import datetime
T1 = datetime.datetime(2010, 1, 1, 1, 0, 0)
channels = squac_client.v1_0_nslc_channels_list(network='uw',chan_search='.hz',startafter=T1,lat_min=48.0,lat_max=49.0)

```

### Get measurements from the database
```
from pytz import timezone
T1 = datetime.datetime(2021, 5, 5, 0, 0, 0).replace(tzinfo=timezone('UTC'))
T2 = datetime.datetime(2021, 5, 6, 0, 0, 0).replace(tzinfo=timezone('UTC'))
metric_id = metric_map['hourly_mean']
for SCNL in channel_map:
    if ( 'ALKI' in SCNL ):
        channel_id = channel_map[SCNL]
        measurements = squac_client.v1_0_measurement_measurements_list(metric=metric_id, channel=channel_id, starttime=T1, endtime=T2)
        print(measurements)
        for measurement in measurements:
            print(SCNL, measurement.starttime, measurement.value)
```
```
ALKI.HNZ.UW.-- 2021-05-05 00:00:00+00:00 -8052.620478744429
ALKI.HNZ.UW.-- 2021-05-05 01:00:00+00:00 -8038.201500393198
ALKI.HNZ.UW.-- 2021-05-05 02:00:00+00:00 -8025.302139634486
ALKI.HNZ.UW.-- 2021-05-05 03:00:00+00:00 -8015.824732216291
ALKI.HNZ.UW.-- 2021-05-05 04:00:00+00:00 -8008.67494948066
ALKI.HNZ.UW.-- 2021-05-05 05:00:00+00:00 -7996.802052950648
ALKI.HNZ.UW.-- 2021-05-05 06:00:00+00:00 -7981.238208571021
ALKI.HNZ.UW.-- 2021-05-05 07:00:00+00:00 -7982.982831052508
ALKI.HNZ.UW.-- 2021-05-05 08:00:00+00:00 -7988.429545457698
ALKI.HNZ.UW.-- 2021-05-05 09:00:00+00:00 -7998.945236619136
ALKI.HNZ.UW.-- 2021-05-05 10:00:00+00:00 -8013.859587440414
ALKI.HNZ.UW.-- 2021-05-05 11:00:00+00:00 -8031.319104701593
ALKI.HNZ.UW.-- 2021-05-05 12:00:00+00:00 -8046.1992965433255
ALKI.HNZ.UW.-- 2021-05-05 13:00:00+00:00 -8062.899260898932
ALKI.HNZ.UW.-- 2021-05-05 14:00:00+00:00 -8085.732994364857
ALKI.HNZ.UW.-- 2021-05-05 15:00:00+00:00 -8102.885438641019
ALKI.HNZ.UW.-- 2021-05-05 16:00:00+00:00 -8114.799750627938
ALKI.HNZ.UW.-- 2021-05-05 17:00:00+00:00 -8117.516571869222
ALKI.HNZ.UW.-- 2021-05-05 18:00:00+00:00 -8112.275245453953
ALKI.HNZ.UW.-- 2021-05-05 19:00:00+00:00 -8109.202730610213
ALKI.HNZ.UW.-- 2021-05-05 20:00:00+00:00 -8102.458216310153
ALKI.HNZ.UW.-- 2021-05-05 21:00:00+00:00 -8091.838130070138
ALKI.HNZ.UW.-- 2021-05-05 22:00:00+00:00 -8071.972390157709
ALKI.HNZ.UW.-- 2021-05-05 23:00:00+00:00 -8050.53769221274
```
