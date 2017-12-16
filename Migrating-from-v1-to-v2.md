# Model `type` and `id` not exposed as a regular model properties anymore

In v4, the model type and id will be available as [`getRecordType()`](Model#getrecordtype) and [`getRecordId()`](Model#getrecordid) methods.

When creating a model, the second argument can be either the model type or an object with `type` and `id` properties.

# Updated minimal dependencies

MobX is still a peer dependency, but version 3 is the minimal requirement.

# Model snapshot format

The model snapshots are in a different format. If you used them only to serialize/deserialize data everything will continue to work as expected.