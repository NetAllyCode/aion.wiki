Data in Aion can be accessed via a RESTful API. The endpoints are documented below.

## Write endpoints

### Insert Point

Inserts a point into Aion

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

Creates a series in aion with a given set of context tags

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

Queries points from a series at a given level

| Method | URL |
|:------:|:---:|
| GET | `/v1/series/{SeriesID}` |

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

### Tag Query

Finds a list of series that fit the given list of tags.

| Method | URL |
|:------:|:---:|
| GET | `/v1/series` |

#### Query Parameters

There are no set query parameters for a **tag query**. Instead, the query parameters are all parsed as tags, with the name of the query parameter being the name of the tag, and the value, the value. For example, doing a GET to `/v1/series?destination=google.com` would return a list of all series with the tag `destination: "google.com"`.

#### Returns

````json
[
    "c682fcee-f713-461f-b540-22c332c7d772"
]
````

| Status | Condition |
|:------:|-----------|
| 200 OK | The query completed successfully |
| 501 Service Unavailable | The tag storage system couldn't be accessed |

### Query

Runs a query based on tags against the Aion database. Will return all datapoints with context tags matching the passed tags.

**WARNING**: If you know you only want to access one series, please use the [Query Series](#query-series) endpoint, as it will not access the tag system, making it faster.

**WARNING**: This API call will potentially make API calls to retrieve series data from nodes other than this one.

| Method | URL |
|:------:|:---:|
| GET | `/v1/datapoints` |

#### Query Parameters

Like a **tag query**, there are no set query parameters for a Query. Instead, all passed query parameters are interpreted as `tag=value` pairs.

#### Returns

````json
{
    "cec8d71a-f74a-4626-8de1-befff1b92af2": [
        {
            "timestamp": "2014-08-04T15:49:42-06:00",
            "attributes": {
                "raw": 79.1
            }
        }
    ]
}
````

| Status | Condition |
|:------:|-----------|
| 200 OK | The query completed successfully |
| 400 Bad Request | No context tags were passed as query parameters |
| 501 Service Unavailable | One of the backing stores (tags or data) couldn't be accessed |
