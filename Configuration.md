Aion's configuration comes from two places.

1. A `schema.yml` resource file that provides the schema.
2. Configuration values from [typesafe config](https://github.com/typesafehub/config) that are used to configure `CassandraDataSource`.

# Schema Description

The schema description file simply describes the schema of the data in cassandra, and implicitly defines the [JAX-RS](https://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services) resources for the REST API.

The `schema.yml` file is loaded as a resource in the `com.netscout.aion2` package, so if you are running in an OSGi environment and plan on providing it via an [OSGi bundle fragment](http://wiki.osgi.org/wiki/Fragment), then you should place it accordingly in that package.

## Example schema.yml

The following example schema would produce *3* tables in `CassandraDataSource`, one for each *index* of the `foo` object.

```yaml
---
objects:
  - name: foo
    fields:
      partition: text
      range: text
      time: timeuuid
      data: blob
    indices:
      - name: single_partition
        partition:
          - partition
        split:
          column: time
          strategy:
            name: duration
            config:
              duration: P1D
        clustering:
          field: time
          order: DESC
      - name: double_partition
        partition:
          - partition
          - range
        split:
          column: time
          strategy:
            name: duration
            config:
              duration: P1D
        clustering:
          field: time
          order: DESC
      - name: no_partition
        partition: []
        split:
          column: time
          strategy:
            name: duration
            config:
              duration: P1D
        clustering:
          field: time
          order: DESC
```

### Generated endpoints

The above example schema would generate the following REST api endpoints.

| Endpoint | HTTP Verb | Description |
| -------- | --------- | ----------- |
| `/foo` | POST | Inserts data in to *all* the index tables for the `foo` object |
| `/foo/single_partition/{partition}` | GET | Gets all the foo objects based on the `parition` value and query parameters representing a range of the split key (`to` and `from` in this case, since the split strategy is a `DurationSplitStrategy`) |
| `/foo/double_partition/{partition}/{range}` | GET | Gets all the foo objects based on the `partition` and `range` values, as well as query parameters for the split key |
| `/foo/no_partition` | GET | Gets all foo objects based solely on query parameters for the split key |
