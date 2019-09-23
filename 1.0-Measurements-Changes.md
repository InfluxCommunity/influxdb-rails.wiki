# 1.0 Release Notes
Version 1.0 of influxdb-rails includes not backward compatible changes to the configuration and the measurements
it emits.

## Configuration

## Measurement Output

In version 1.0 we switched from emitting eight different measurements based on [Active Support Instrumentation](https://guides.rubyonrails.org/active_support_instrumentation.html) hooks to one measurement called `rails` and one measurement called `exceptions`. We changed this to support easier aggregation across data in the `rails` measurement, to simplify our configuration and to stay closer to the InfluxDB/Grafana nomenclature. 

Below you find a table of what moved where.

| 0.4.x  | 1.0.x (measurement: `rails`) |
|---|---|
| measurement: `rails.controller` | tag-key: `hook`, tag-value: `process_action`, field-key: `controller`  |
| measurement: `rails.view` | tag-key: `hook`, tag-value: `process_action`, field-key: `view` |
| measurement: `rails.db` | tag-key: `hook`, tag-value: `process_action`, field-key: `db` |
| measurement: `rails.render_template` | tag-key: `hook`, tag-value: `render_template` |
| measurement: `rails.render_partial` | tag-key: `hook`, tag-value: `render_partial` |
| measurement: `rails.render_collection` | tag-key: `hook`, tag-value: `render_collection` |
| measurement: `rails.render_collection` | tag-key: `hook`, tag-value: `render_collection` |
| measurement: `rails.sq` | tag-key: `hook`, tag-value: `sql` |
| measurement: `exceptions` | measurement: `exceptions` |

See the [InfluxDB Key Concepts](https://docs.influxdata.com/influxdb/v1.7/concepts/key_concepts/#measurement) documentation about what measurement, tag-key, tag-value and field-key mean.
