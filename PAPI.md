# API Methods

## Query Queue Methods

Have a `/qq` prefix.

### /qq/new

**Arguments**: None

**Required Permissions**: None

**Returns**: application/json

```
[{"iql": {"query": {"count": [["@name"], {"simple": [{"and": [{"or": [{"eq": ["@name", "ecn.connectivity.works"]}, {"eq": ["@name", "ecn.connectivity.broken"]}, {"eq": ["@name", "ecn.connectivity.transient"]}, {"eq": ["@name", "ecn.connectivity.offline"]}]}, {"ge": ["@time_from", {"time": [1477958400]}]}, {"le": ["@time_to", {"time": [1480550399]}]}]}]}, "asc"]}}, "start_time": null, "id": "1d7c8d68245160a38c65d12ff435d6f2aaa00674", "duration": null}]
```

**Errors**:
 - 400 - if the error is on the client side

### /qq/running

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

### /raw/upload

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
{"file_hash" : <string> hash of the received file}
```

**Errors**:
 - 400 - if the error is on the client side. Check the `error` field of the response.

**Curl Example**
```
curl -X POST -H "X-API-KEY: Put Your KEY here" -F data=@txt.txt 'http://<apibase>/raw/upload?metadata=\{"filename":"txt.txt","campaign":"testing","format":"txt","start_time":0,"stop_time":1\}
```

Metadata schema:
```
{"filename" : <string>,
 "campaign" : <string>,
 "format" : <string>,
 "start_time": <integer> (unix timestamp, seconds),
 "stop_time": <integer> (unix timestamp, seconds)}
```

You may add additional fields. The file will be physically stored in `<RAW_UPLOAD_FOLDER>/<campaign>/<filename>`. 
`campaign` and `filename` will go through ASCII conversion and have special characters removed to create a safe filesystem path. Please use ASCII only names of `[a-zA-Z0-9_\-]` if possible although this is not strictly required. You should check to see whether the returned hash of the file matches.