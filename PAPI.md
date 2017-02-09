# PAPI

## API Methods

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