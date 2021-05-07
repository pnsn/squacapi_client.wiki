### Requirements

Python 2.7 and 3.4+

### Installation via pip

```sh
pip install git+https://github.com/pnsn/squacapi_client.git@v2.0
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
    no_squacapi = False
except Exception as e:
    print("Info: squacapi_client not available, cannot use --squac option")
    no_squacapi = True

try:
    USER = os.environ['SQUACAPI_USER']
    PASSWORD = os.environ['SQUACAPI_PASSWD']
except KeyError:
    sys.exit("Requires ENV vars SQUACAPI_USER, SQUACAPI_PASSWD")

# Iniate the client
squac_client = get_client(USER, PASSWORD)

```

### Metrics
```
# Example: retrieve all metrics
metrics = client.v1_0_measurement_metrics_list()

# Example: Using params to filter
metrics = client.v1_0_measurement_metrics_list(name='rawrms')

```
