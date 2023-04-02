File `c_src/metadata_schema.fbs` can be downloaded from [tensorflow/tflite-support](https://github.com/tensorflow/tflite-support/blob/master/tensorflow_lite_support/metadata/metadata_schema.fbs).

To generate `c_src/metadata_schema_generated.h`, we need FlatBuffer compiler, `flatc`, and its version should be `2.0.6` (which can be downloaded [here](https://github.com/google/flatbuffers/releases/tag/v2.0.6)).

```shell
cd c_src
flatc -c metadata_schema.fbs
```
