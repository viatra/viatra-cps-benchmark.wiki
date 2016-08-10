The CPS benchmark compares the performance of different **tools** when executing a given **scenario** consisting of a sequence of **phases** with different **cases**.
* Tools can be complex configurations (e.g. a given model-to-model transformation and code generator pair).
* Scenarios describe what phases should be performed by the tools and in which order.
* Each phase defines a separate part of the scenario that can be measured with metrics (e.g. runtime or memory usage).
* A case specifies the input model and other aspects that depend on it (e.g. model modifications).

## Tools



Tool | Description
----|----
 | as

## Scenarios

### Toolchain

### M2M only

### Query

## Phases

### Generic call context

### Case-specific implementations

Tool | Modify | Multiply | Persist | Read 
---|---|---|---|---

## Cases

## Benchmark configuration file

The following is an example of the JSON format for defining benchmark configurations:
* Each element of the root `benchmark` is considered a separate configuration.
* Each configuration is executed by taking the Cartesian product of each array element.
* All elements are currently mandatory!
* For the possible String values, see the corresponding Enums in the code.

The available configurations are found in `data.json` files in the [scripts/configs/_config_](https://github.com/viatra/viatra-cps-benchmark/tree/master/scripts/configs) folders.

```json
{
  "benchmark": [
    {
      "scenario" : "TOOLCHAIN_BATCH",
      "cases" : [
        "STATISTICS_BASED"
      ],
      "transformation_types": [
        "BATCH_SIMPLE",
        "BATCH_OPTIMIZED",
        "BATCH_VIATRA_QUERY_RETE",
        "BATCH_VIATRA_QUERY_LOCAL_SEARCH",
        "BATCH_VIATRA_QUERY_LOCAL_SEARCH_NO_FLAT",
        "BATCH_VIATRA_QUERY_LOCAL_SEARCH_DUMB_PLANNER",
        "BATCH_VIATRA_QUERY_LOCAL_SEARCH_WO_INDEXER",
        "BATCH_VIATRA_TRANSFORMATION"
      ],
      "generator_types": [
        "TEMPLATE"
      ],
      "scales": [1,2,4,8,16,32,64],
      "timeout": 1000,
      "runs": 5
    },
    {
      "scenario" : "TOOLCHAIN_INCREMENTAL",
      "cases" : [
        "STATISTICS_BASED"
      ],
      "transformation_types": [
        "INCR_VIATRA_QUERY_RESULT_TRACEABILITY",
        "INCR_VIATRA_EXPLICIT_TRACEABILITY",
        "INCR_VIATRA_AGGREGATED",
        "INCR_VIATRA_TRANSFORMATION"
      ],
      "generator_types": [
        "TEMPLATE"
      ],
      "scales": [1,2,4,8,16,32,64],
      "timeout": 1000,
      "runs": 5
    },
    {
      "scenario" : "TOOLCHAIN_BATCH",
      "cases" : [
        "STATISTICS_BASED"
      ],
      "transformation_types": [
        "BATCH_VIATRA_TRANSFORMATION"
      ],
      "generator_types": [
        "JDT"
      ],
      "scales": [1,2,4,8,16,32,64],
      "timeout": 1000,
      "runs": 5
    },
    {
      "scenario" : "TOOLCHAIN_INCREMENTAL",
      "cases" : [
        "STATISTICS_BASED"
      ],
      "transformation_types": [
        "INCR_VIATRA_AGGREGATED",
        "INCR_VIATRA_TRANSFORMATION"
      ],
      "generator_types": [
        "JDT"
      ],
      "scales": [1,2,4,8,16,32,64],
      "timeout": 1000,
      "runs": 5
    }
  ]
}
```