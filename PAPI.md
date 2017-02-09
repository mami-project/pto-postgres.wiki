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

**Curl Example**
```
curl -X POST -H "X-API-KEY: Put Your KEY here" -F data=@txt.txt 'http://<apibase>/raw/upload?metadata=\{"filename":"txt.txt","campaign":"testing","start_time":0,"stop_time":1\}
```

Metadata schema:
```
{"filename" : <string>,
 "campaign" : <string>,
 "start_time": <integer> (unix timestamp, seconds),
 "stop_time": <integer> (unix timestamp, seconds)}
```

You may add additional fields.