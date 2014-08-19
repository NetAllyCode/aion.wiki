# RESTful API
Data in Aion can be accessed via a RESTful API. The endpoints are documented below.

## Write endpoints

### Insert Point

| Method | URL |
|:------:|:---:|
| POST | `/v1/series/{SeriesID}` |

#### Body

````json
{
    "timestamp": 1234,
    "attributes": {
        "raw": 79.1,
    }
}
````

#### Returns

| Status | Condition |
|:------:|-----------|
| 200 OK | Write was successful |
| 400 Bad Request | Invalid body JSON object was passed |
| 501 Service Unavailable | Backing database could not be contacted |

### Create Series

| Method | URL |
|:------:|:---:|
| POST | `/v1/series` |

#### Body

````json
{
  "tags": {
    "destination": "google.com",
    "source": "probe0"
  }
}
````

#### Returns

````json
{
  "id": "b8914370-0edf-419b-8882-95bab8cda2ca"
}
````

| Status | Condition |
|:------:|-----------|
| 200 OK | Series create was successful |
| 400 Bad Request | Bad JSON object was passed |
| 501 Service Unavailable | The tag storage system could not be accessed |

## Read Endpoints

### Query Series

| Method | URL |
|:------:|:---:|
| GET | `/v1/series/{SeriesID` |

#### Query Parameters

| Name | Purpose | Optional? |
|:----:|---------|:---------:|
| s | Start time of the query | No |
| e | End time of the query | No |
| l | Level from which to query | No |
| a | Attributes to read in the query | Yes |

#### Returns

````json
[
    {
        "timestamp": "2014-08-04T15:49:42-06:00",
        "attributes": {
            "raw": 79.1
        }
    }
]
````

| Status | Condition |
|:------:|-----------|
| 200 OK | The query completed successfully |
| 400 Bad Request | Missing or invalid query parameters |
| 501 Service Unavailable | The backing database could not be accessed |