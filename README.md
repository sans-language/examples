# Sans Examples

> [!WARNING]
> **Experimental — Alpha**
> Sans is an experiment in using AI to build a language for AI. It is currently in an alpha state.

55 complete, runnable Sans programs organized by category. Every example compiles and runs — no snippets.

Try any example in the [Sans Playground](https://sans.dev/play) or run locally:

```sh
sans build examples/basics/01_hello.sans
./01_hello
```

## Basics (01-10)

| # | File | Description |
|---|------|-------------|
| 01 | [hello](basics/01_hello.sans) | Hello world, string interpolation |
| 02 | [variables](basics/02_variables.sans) | Immutable, mutable, compound assignment |
| 03 | [functions](basics/03_functions.sans) | Regular, expression, default params |
| 04 | [arrays](basics/04_arrays.sans) | Create, push, map, filter, find, reduce |
| 05 | [maps](basics/05_maps.sans) | Create, set/get, iteration, keys/vals |
| 06 | [strings](basics/06_strings.sans) | Methods: len, split, contains, replace, slicing |
| 07 | [control_flow](basics/07_control_flow.sans) | if/else, ternary, while, for, break, continue |
| 08 | [structs](basics/08_structs.sans) | Structs, generic structs, traits |
| 09 | [enums](basics/09_enums.sans) | Enum definition, match with destructuring |
| 10 | [error_handling](basics/10_error_handling.sans) | Result, Option, ? operator, unwrap_or |

## Data Processing (11-20)

| # | File | Description |
|---|------|-------------|
| 11 | [json_build](data/11_json_build.sans) | Build JSON objects and arrays |
| 12 | [json_parse](data/12_json_parse.sans) | Parse JSON, access nested fields |
| 13 | [json_transform](data/13_json_transform.sans) | Parse, modify, re-stringify JSON |
| 14 | [csv_parser](data/14_csv_parser.sans) | Parse CSV data, process rows |
| 15 | [word_counter](data/15_word_counter.sans) | Word frequencies using maps |
| 16 | [file_read_write](data/16_file_read_write.sans) | Write, read, append files |
| 17 | [data_pipeline](data/17_data_pipeline.sans) | Parse, filter, map, aggregate chain |
| 18 | [sort_and_search](data/18_sort_and_search.sans) | Sort arrays, binary search |
| 19 | [tuple_operations](data/19_tuple_operations.sans) | Multi-return, destructuring, enumerate/zip |
| 20 | [config_parser](data/20_config_parser.sans) | Parse key=value config into map |

## Patterns (21-30)

| # | File | Description |
|---|------|-------------|
| 21 | [pattern_matching](patterns/21_pattern_matching.sans) | Match on ints, strings, enums, guards |
| 22 | [closures](patterns/22_closures.sans) | Closures, capture, function pointers |
| 23 | [builder_pattern](patterns/23_builder_pattern.sans) | Builder pattern with structs |
| 24 | [state_machine](patterns/24_state_machine.sans) | Enum-based state machine |
| 25 | [iterator_chains](patterns/25_iterator_chains.sans) | map/filter/reduce chains, zip, enumerate |
| 26 | [option_chaining](patterns/26_option_chaining.sans) | Option propagation, unwrap_or |
| 27 | [result_combinators](patterns/27_result_combinators.sans) | map, and_then, map_err, or_else |
| 28 | [generic_structs](patterns/28_generic_structs.sans) | Generic structs, stack implementation |
| 29 | [trait_objects](patterns/29_trait_objects.sans) | Traits, impl, dyn dispatch |
| 30 | [recursion](patterns/30_recursion.sans) | Factorial, fibonacci, GCD, tree traversal |

## Concurrency (31-40)

| # | File | Description |
|---|------|-------------|
| 31 | [spawn_join](concurrency/31_spawn_join.sans) | Basic thread spawning and joining |
| 32 | [channels](concurrency/32_channels.sans) | Send/receive via channels |
| 33 | [worker_pool](concurrency/33_worker_pool.sans) | Worker threads processing from channel |
| 34 | [mutex_counter](concurrency/34_mutex_counter.sans) | Shared counter protected by mutex |
| 35 | [fan_out_fan_in](concurrency/35_fan_out_fan_in.sans) | Fan-out/fan-in pattern |
| 36 | [producer_consumer](concurrency/36_producer_consumer.sans) | Producer-consumer with channels |
| 37 | [parallel_sum](concurrency/37_parallel_sum.sans) | Parallel array sum |
| 38 | [pipeline](concurrency/38_pipeline.sans) | Multi-stage concurrent pipeline |
| 39 | [countdown_latch](concurrency/39_countdown_latch.sans) | N threads signal completion |
| 40 | [concurrent_map](concurrency/40_concurrent_map.sans) | Parallel map operation |

## Applications (41-55)

| # | File | Description |
|---|------|-------------|
| 41 | [calculator](apps/41_calculator.sans) | Expression evaluator |
| 42 | [todo_list](apps/42_todo_list.sans) | In-memory todo list with structs |
| 43 | [fizzbuzz](apps/43_fizzbuzz.sans) | Classic FizzBuzz |
| 44 | [temperature](apps/44_temperature.sans) | Temperature converter C/F |
| 45 | [matrix](apps/45_matrix.sans) | Matrix operations (flat array) |
| 46 | [base64](apps/46_base64.sans) | Base64 encoder |
| 47 | [linked_list](apps/47_linked_list.sans) | Index-based linked list |
| 48 | [key_value_store](apps/48_key_value_store.sans) | KV store with maps |
| 49 | [log_analyzer](apps/49_log_analyzer.sans) | Parse and analyze log lines |
| 50 | [text_stats](apps/50_text_stats.sans) | Text statistics (words, lines, chars) |
| 51 | [roman_numerals](apps/51_roman_numerals.sans) | Integer to/from Roman numerals |
| 52 | [password_gen](apps/52_password_gen.sans) | Random password generator |
| 53 | [histogram](apps/53_histogram.sans) | Text histogram display |
| 54 | [ring_buffer](apps/54_ring_buffer.sans) | Circular buffer |
| 55 | [task_scheduler](apps/55_task_scheduler.sans) | Priority-based task scheduler |

## Contributing

Examples should follow Sans conventions:
- Use short type aliases (`I`, `S`, `B`, `F`)
- Use short function names (`p`, `str`, `jp`, `jfy`)
- Every example must compile and run: `sans build file.sans && ./file`
- Keep examples self-contained (no imports)
