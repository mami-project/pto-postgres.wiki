# API Methods

## Permissions

- u: Allows uploading files. `u` includes `r`.
- r: Allows downloading/listing upload entries and raw data files.

## General methods

### /upload-stats

**Arguments**: None

**Required Permissions**: None

**Returns**: application/json

```
{"ecn-june16": {"file_size": 528.31103515625, "count": 2}, "mustgofaster-tfo": {"file_size": 133.6996612548828, "count": 4}, "ecn-june": {"file_size": null, "count": 3}, "ecn-july": {"file_size": null, "count": 6}, "testing": {"file_size": 8.58306884765625e-06, "count": 4}, "copycat-april": {"file_size": 3805.223413467407, "count": 1}, "tracebox-16": {"file_size": 1403702.4273290634, "count": 1740}, "modern-times": {"file_size": 640.6513414382935, "count": 690}, "ecn-august": {"file_size": null, "count": 6}, "more-is-better": {"file_size": 11773.899026870728, "count": 175}}
```

**Errors**: None

**Caching**: Results will be cached server-side. Don't expect data to be newer than 15 minutes. 

## Key Managament Methods

### /revoke-key

Revoke your key by removing all permissions. 

**Arguments**: None

**Required Permissions**: None

**Headers**:
 - X-API-KEY: API key

**Returns**: application/json

```
{"msg":"ok"}
```

**Errors**: 
 - 400 - if the error is on the client side

## Query Queue Methods

Have a `/qq` prefix.

### /qq/get

Return a raw query queue entry.

**Arguments**: 
 - id - id of the query

**Required Permissions**: None

**Returns**: application/json

```
[{"state": "done", "sql_query": "SELECT z.name, COUNT(z.name) AS count FROM (SELECT * FROM observation_fixed l0 WHERE  (((l0.name = 'ecn.connectivity.works') or (l0.name = 'ecn.connectivity.broken') or (l0.name = 'ecn.connectivity.transient') or (l0.name = 'ecn.connectivity.offline')) and (l0.time_from >= (to_timestamp(1477958400)::TIMESTAMP WITHOUT TIME ZONE)) and (l0.time_to <= (to_timestamp(1480550399)::TIMESTAMP WITHOUT TIME ZONE)))) z\nGROUP BY z.name ORDER BY count asc  LIMIT 4096 ", "iql": {"query": {"count": [["@name"], {"simple": [{"and": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.transient"]}, {"eq": ["@name", "ecn.connectivity.offline"]}]}, {"ge": ["@time_from", {"time": [1477958400]}]}, {"le": ["@time_to", {"time": [1480550399]}]}]}]}, "asc"]}}, "stop_time": 1486719157.0, "result": {"results": [{"name": "ecn.connectivity.transient", "count": 11107}, {"name": "ecn.connectivity.broken", "count": 30026}, {"name": "ecn.connectivity.offline", "count": 340549}, {"name": "ecn.connectivity.works", "count": 11532687}]}, "start_time": 1486715364.0, "id": "1d7c8d68245160a38c65d12ff435d6f2aaa00674"}]
```

**Errors**:
 - 400 - if the error is on the client side.

### /qq/new

Show new queries in the queue that are not currently running.

**Arguments**: None

**Required Permissions**: None

**Returns**: application/json

```
[{"iql": {"query": {"count": [["@name"], {"simple": [{"and": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.transient"]}, {"eq": ["@name", "ecn.connectivity.offline"]}]}, {"ge": ["@time_from", {"time": [1477958400]}]}, {"le": ["@time_to", {"time": [1480550399]}]}]}]}, "asc"]}}, "start_time": null, "id": "1d7c8d68245160a38c65d12ff435d6f2aaa00674", "duration": null}]
```

**Errors**:
 - 400 - if the error is on the client side

### /qq/recent

Show recentely completed queries.

**Arguments**: None

**Required Permissions**: None

**Returns**: application/json

```
[{"id": "f187b71a7da94501aa094b91cf865dd018659e9f", "iql": {"query": {"count-distinct": [["@full_path", "@full_path", "@full_path", "@full_path"], {"simple": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.offline"]}, {"eq": ["@name", "ecn.connectivity.transient"]}]}]}, "asc"]}}}, {"id": "bf02821a41d428e188b28d02be4b42a723a8057c", "iql": {"query": {"count-distinct": [["@full_path", "@full_path", "@name", "@full_path"], {"simple": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.offline"]}, {"eq": ["@name", "ecn.connectivity.transient"]}]}]}, "asc"]}}}, {"id": "2de8d7037d4155cffb6970de450ea19640a9e49a", "iql": {"query": {"count": [["@observation_set", "@observation_set", "@name"], {"simple": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.offline"]}, {"eq": ["@name", "ecn.connectivity.transient"]}]}]}, "asc"]}}}, {"id": "2b9b11957f6c63162ca885936aa5f793cc819e39", "iql": {"query": {"count-distinct": [["@full_path", "@name", "@observation_set", "@observation_set"], {"simple": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.offline"]}, {"eq": ["@name", "ecn.connectivity.transient"]}]}]}, "asc"]}}}, {"id": "dcb0407dbc18a6fbcf601e2f959ba72b8268df7e", "iql": {"query": {"count-distinct": [["@name", "@year", "@full_path", "@observation_set"], {"simple": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.offline"]}, {"eq": ["@name", "ecn.connectivity.transient"]}]}]}, "asc"]}}}, {"id": "ed36f9778ae50d39abdfbbfa6d97b0d62ae0d870", "iql": {"query": {"count-distinct": [["@location", "@week", "@name", "@full_path"], {"simple": [{"and": [{"or": [{"eq": ["@name", "ecn.connectivity.super.works"]}, {"eq": ["@name", "ecn.connectivity.super.broken"]}, {"eq": ["@name", "ecn.connectivity.super.offline"]}, {"eq": ["@name", "ecn.connectivity.super.transient"]}, {"eq": ["@name", "ecn.connectivity.super.weird"]}]}, {"ge": ["@time_from", {"time": [1480550400]}]}, {"le": ["@time_to", {"time": [1483228799]}]}]}]}, "asc"]}}}, {"id": "6db332e1389624d7da1869ca9f0a949810155399", "iql": {"query": {"count-distinct": [["@location", "@week", "@name", "@full_path"], {"simple": [{"and": [{"or": [{"eq": ["@name", "ecn.connectivity.super.works"]}, {"eq": ["@name", "ecn.connectivity.super.broken"]}, {"eq": ["@name", "ecn.connectivity.super.offline"]}, {"eq": ["@name", "ecn.connectivity.super.transient"]}, {"eq": ["@name", "ecn.connectivity.super.weird"]}]}, {"ge": ["@time_from", {"time": [1477958400]}]}, {"le": ["@time_to", {"time": [1480550399]}]}]}]}, "asc"]}}}, {"id": "c3b08930ddb240b5cf8c3199d24f4299b7594d93", "iql": {"query": {"count": [["@month", "@week", "@name"], {"simple": [{"and": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.offline"]}, {"eq": ["@name", "ecn.connectivity.transient"]}]}, {"ge": ["@time_from", {"time": [1477958400]}]}, {"le": ["@time_to", {"time": [1485907199]}]}]}]}, "asc"]}}}, {"id": "42208118b06cab48729178f1837a37e036ebe2ec", "iql": {"query": {"count": [["@week", "@name"], {"simple": [{"and": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.offline"]}, {"eq": ["@name", "ecn.connectivity.transient"]}]}, {"ge": ["@time_from", {"time": [1477958400]}]}, {"le": ["@time_to", {"time": [1480550399]}]}]}]}, "asc"]}}}, {"id": "e8dbcbafc809967d1d5a682c8391ff2a9e5b393b", "iql": {"query": {"count": [["@name"], {"simple": [{"and": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.transient"]}, {"eq": ["@name", "ecn.connectivity.offline"]}]}, {"ge": ["@time_from", {"time": [1483228800]}]}, {"le": ["@time_to", {"time": [1485907199]}]}]}]}, "asc"]}}}, {"id": "da84d2623d4bfcd842e89c0d05d822d18ac57d13", "iql": {"query": {"count": [["@name"], {"simple": [{"and": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.transient"]}, {"eq": ["@name", "ecn.connectivity.offline"]}]}, {"ge": ["@time_from", {"time": [1480550400]}]}, {"le": ["@time_to", {"time": [1483228799]}]}]}]}, "asc"]}}}, {"id": "1d7c8d68245160a38c65d12ff435d6f2aaa00674", "iql": {"query": {"count": [["@name"], {"simple": [{"and": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.transient"]}, {"eq": ["@name", "ecn.connectivity.offline"]}]}, {"ge": ["@time_from", {"time": [1477958400]}]}, {"le": ["@time_to", {"time": [1480550399]}]}]}]}, "asc"]}}}]
```

**Errors**:
 - 400 - if the error is on the client side.

### /qq/running

Show running queries.

**Argumnets**: None

**Required Permissions**: None

**Returns**: application/json

```
[{"iql": {"query": {"count": [["@name"], {"simple": [{"and": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.transient"]}, {"eq": ["@name", "ecn.connectivity.offline"]}]}, {"ge": ["@time_from", {"time": [1477958400]}]}, {"le": ["@time_to", {"time": [1480550399]}]}]}]}, "asc"]}}, "start_time": 1486715364.0, "id": "1d7c8d68245160a38c65d12ff435d6f2aaa00674", "duration": 3657.728924}]
```

**Errors**:
 - 400 - if the error is on the client side

## Raw Data Methods

Have a `/raw` prefix.

### /raw/download

Download raw data file from the observatory.

**Arguments**:
 - filesystem_path : Path of the file

**Headers**:
 - X-API-KEY: API key

**Response**: application/octet-stream

**Errors**:
 - 400 - if the error is on the client side
 - 404 - if upload not found

### /raw/upload

Upload raw data file to the observatory.

**Arguments**: 
 - metadata - JSON document with metadata

**Accepts**: multipart
 - data - Raw data to upload

**Headers**:
 - X-API-KEY - API key

**Required permissions**:
 - u

**Returns**: application/json

```
{"file_hash" : <string> hash of the received file, "filesystem_path" : <string> where the file was saved to}
```

**Errors**:
 - 400 - if the error is on the client side. Check the `error` field of the response.

**Curl Example**
```
curl -X POST -H "X-API-KEY: Put Your KEY here" -F data=@txt.txt '<apibase>/raw/upload?metadata=\{"filename":"txt.txt","campaign":"testing","filetype":"txt","start_time":0,"stop_time":1\}
```

Metadata schema:
```
{"filename" : <string> Name of the file,
 "campaign" : <string> Name of the measurement campaign,
 "filetype" : <string> Filetype (e.g. fjson-bz2),
 "start_time": <integer> (unix timestamp, seconds) time of start of measurements in this file,
 "stop_time": <integer> (unix timestamp, seconds) time of end of measurements in this file}
```

You may add additional fields. The file will be physically stored in `<RAW_UPLOAD_FOLDER>/<campaign>/<filename>`. 
`campaign` and `filename` will go through ASCII conversion and have special characters removed to create a safe filesystem path. Please use ASCII only names of `[a-zA-Z0-9_\-]` if possible although this is not strictly required. You should check to see whether the returned hash of the file matches. `start_time` and `stop_time` indicate the measurement time window.

### /raw/upload-entries

Get all raw upload entries for a campaign.

**Arguments**:
 - campaign - campaign

**Headers**:
 - X-API-KEY: API key

**Required Permissions**:
 - r

**Returns**: application/json

```
[{"uploader": "munt", "campaign": "testing", "start_time": 0.0, "stop_time": 1.0, "filesystem_path": "testing/flibxt.txt", "time_of_upload": 1486729383.0, "file_hash": "55ca6286e3e4f4fba5d0448333fa99fc5a404a73", "metadata": {"stop_time": 1, "start_time": 0, "campaign": "testing", "filename": "flibxt.txt", "filetype": "txt"}, "time_of_invalidation": null}, {"uploader": "munt", "campaign": "testing", "start_time": 0.0, "stop_time": 1.0, "filesystem_path": "testing/test.txt", "time_of_upload": 1486883449.0, "file_hash": "e132114ad167933516172b7200b1250834d751a5", "metadata": {"stop_time": 1, "start_time": 0, "campaign": "testing", "filename": "test.txt", "filetype": "txt"}, "time_of_invalidation": null}, {"uploader": "munt", "campaign": "testing", "start_time": 0.0, "stop_time": 1.0, "filesystem_path": "testing/blubberlutsch.txt", "time_of_upload": 1486729701.0, "file_hash": "55ca6286e3e4f4fba5d0448333fa99fc5a404a73", "metadata": {"stop_time": 1, "start_time": 0, "campaign": "testing", "filename": "blubberlutsch.txt", "filetype": "txt"}, "time_of_invalidation": null}, {"uploader": "munt", "campaign": "testing", "start_time": 0.0, "stop_time": 1.0, "filesystem_path": "testing/flabxt.txt", "time_of_upload": 1486717132.0, "file_hash": "55ca6286e3e4f4fba5d0448333fa99fc5a404a73", "metadata": {"start_time": 0, "filetype": "txt", "stop_time": 1, "format": "", "campaign": "testing", "filename": "flabxt.txt"}, "time_of_invalidation": null}]
```

**Errors**:
 - 400 - if the error is on the client side.

### /raw/upload-entry

Get a raw upload entry

**Arguments**:
 - filesystem_path - relative path
 - file_hash - sha1 hash of the file

You may specify either `filesystem_path` or `file_hash`.

**Headers**:
 - X-API-KEY: API key

**Required Permissions**:
 - r

**Returns**: application/json

```
[{"uploader": "munt", "campaign": "testing", "file_hash": "55ca6286e3e4f4fba5d0448333fa99fc5a404a73", "start_time": 0.0, "filesystem_path": "testing/flabxt.txt", "time_of_upload": 1486717132.0, "metadata": {"campaign": "testing", "start_time": 0, "format": "txt", "filename": "flabxt.txt", "stop_time": 1}, "time_of_invalidation": null, "stop_time": 1.0}]
```

**Errors**:
 - 400 - if the error is on the client side

