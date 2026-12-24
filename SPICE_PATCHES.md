<!--
  ~ Licensed to the Apache Software Foundation (ASF) under one
  ~ or more contributor license agreements.  See the NOTICE file
  ~ distributed with this work for additional information
  ~ regarding copyright ownership.  The ASF licenses this file
  ~ to you under the Apache License, Version 2.0 (the
  ~ "License"); you may not use this file except in compliance
  ~ with the License.  You may obtain a copy of the License at
  ~
  ~   http://www.apache.org/licenses/LICENSE-2.0
  ~
  ~ Unless required by applicable law or agreed to in writing,
  ~ software distributed under the License is distributed on an
  ~ "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
  ~ KIND, either express or implied.  See the License for the
  ~ specific language governing permissions and limitations
  ~ under the License.
-->

# Spice patches

What this fork carries on top of [apache/iceberg-rust](https://github.com/apache/iceberg-rust), up to
`e346482a8`, the commit `spiceai-0.11.0-df-56` is cut from. The upstream base is the `0.11.x` release
branch at `051dd9f65`, merged in `fa19f22c1`.

| Status | Commits | Meaning |
|---|---|---|
| present | 23 | The change is in this line, and upstream does not have it. |
| upstreamed | 4 | The change is in this line, and upstream has it too. |
| superseded | 12 | A later commit on this line replaces it (a dependency pin, a lockfile, or a rewrite), named beside it. |
| dropped | 1 | Not on this line, with the reason beside it. |

The merges and four of upstream's own 0.10.x release commits (`71c9c5291`, `b882e6365`, `162ce6f34`,
`04ae06bdb`) are not counted.

## Why this line does not merge upstream

This line only moves to DataFusion 56 and Arrow 60, with the fixes that move needs. Upstream now keeps its
DataFusion integration in [apache/datafusion-iceberg](https://github.com/apache/datafusion-iceberg);
moving to it is tracked in [spiceai/spiceai#17901](https://github.com/spiceai/spiceai/issues/17901).
Upstream's `0.11.x` has nine commits after the merge point, `v0.11.0` among them, that are not here.

## Added for DataFusion 56

| Change | What breaks without it | Test |
|---|---|---|
| Arrow 60 API changes, from [#3257](https://github.com/apache/iceberg-rust/pull/3257) | The build | the build |
| NaN is left out of column bounds, from [#3539](https://github.com/apache/iceberg-rust/pull/3539) | Parquet 60 writes a NaN minimum and maximum for a column chunk that is all NaN, and they become the bounds of the data file | `test_min_max_aggregator_skips_nan_bounds` |
| The internal `_partition` column is removed before a batch is written, as [apache/datafusion-iceberg](https://github.com/apache/datafusion-iceberg) does in `344c0d7` | `INSERT` into a partitioned table fails | `test_insert_into_partitioned` |
| A partitioned write is refused when the table has its own column named `_partition` | With matching field ids, the table's column is removed in place of the computed one, and rows go to the wrong partition | `test_task_writer_rejects_table_column_named_partition` |
| A file, row group or page known to hold NaN is not skipped by its float bounds when a NaN row can match | Parquet 60 keeps a maximum of `-0.0` (59 wrote `0.0`) and keeps the page index when a page is all NaN, so `x >= 0.0` or `x > 5` loses NaN rows it returned before | `test_float_bounds_do_not_drop_nan_rows`, `test_page_pruning_keeps_nan_rows` |
| `NOT` is rewritten before row groups are pruned, from [#3416](https://github.com/apache/iceberg-rust/pull/3416); the row filter keeps the original predicate | A scan task built by a caller with `NOT (x > 5)` loses the rows next to a NaN | `test_not_predicate_keeps_rows_next_to_nan`, `test_not_predicate_on_a_column_missing_from_the_file` |
| A page whose bounds cannot be compared with the predicate is kept, from [#3507](https://github.com/apache/iceberg-rust/pull/3507) | Parquet 60 keeps the page index when a page is all NaN, so page pruning loses matching rows of a column promoted from `float` to `double` | `test_page_pruning_keeps_rows_of_a_promoted_float_column` |
| A partitioned scan stays aligned with DataFusion's own hash repartitioning (no change needed) | A join on the partition column loses rows | `test_identity_partitioned_scan_joins_repartitioned_input` |

The arrow-rs and DataFusion pins in `Cargo.toml` are heads of open pull requests
([spiceai/arrow-rs#42](https://github.com/spiceai/arrow-rs/pull/42),
[spiceai/datafusion#357](https://github.com/spiceai/datafusion/pull/357)). Move them to the merged
commits before this line is released.

## Every commit

| Commit | Date | Change | Status | Note |
|---|---|---|---|---|
| `b31cd812b` | 2026-06-04 | Extend file metadata (DF53 re-apply; reduced) | dropped | Only a README whitespace change is left. Upstream moved OpenDAL out of the core crate, so `FileIO::lister` and `FileMetadata::mode` have no place there, and Spice does not call them. |
| `c9f1c851f` | 2026-06-04 | Implement AWS Sigv4 support for Iceberg REST catalogs on Glue | superseded | By `fa19f22c1`, which rewrites it on the `AuthManager` API that upstream added in `c1f45f883` ([#2838](https://github.com/apache/iceberg-rust/pull/2838)): `crates/catalog/rest/src/auth/sigv4.rs`. Upstream `main` has its own version since [#2660](https://github.com/apache/iceberg-rust/pull/2660). |
| `17688c5b7` | 2026-06-04 | Implement limit push down for IcebergTableProvider (#19) | present | Upstream has the limit in the DataFusion layer ([#2006](https://github.com/apache/iceberg-rust/pull/2006)); this passes it on to the Parquet reader. |
| `c005c8d28` | 2026-08-14 | fix: restore limit push-down wiring lost during cherry-pick conflict resolution | present | Same patch. |
| `555948e24` | 2026-06-04 | Expose IcebergTableProvider::try_new as public | present |  |
| `7571d72e9` | 2026-06-04 | Add RowDeltaAction for row-level deletes via delete files (#28) | present | Open upstream in another form: [#2203](https://github.com/apache/iceberg-rust/pull/2203). |
| `18edfd12d` | 2026-06-04 | style: cargo fmt row_delta.rs tests | present |  |
| `f67e44ca9` | 2026-06-04 | fix(rest/sigv4): use BehaviorVersion::latest() to clear clippy -D deprecated | superseded | By `fa19f22c1`, the same rewrite as `c9f1c851f`. |
| `58bc6e96a` | 2026-06-04 | fix(rest): drop unused aws-sdk-sts dep to satisfy cargo-machete | superseded | By `fa19f22c1`. It removes a dependency that `c9f1c851f` added, and the rewrite does not have it. |
| `c31e9d7bf` | 2026-08-14 | fix: adapt RowDeltaAction to v0.10.0's SnapshotProducer/manifest-list-reader API | present |  |
| `d20df4a62` | 2026-06-15 | feat(datafusion): parallel file scanning with eager task bucketing (#43) | present | Closed upstream without merging: [#2298](https://github.com/apache/iceberg-rust/pull/2298). |
| `aab487e63` | 2026-06-17 | Upgrade to DataFusion 54 | superseded | By `e522dc400`, then `7b91b6190`. |
| `e43f98396` | 2026-06-21 | feat(datafusion): support pinned snapshot reads in IcebergTableProvider (#45) | present | A similar change was closed upstream: [#2862](https://github.com/apache/iceberg-rust/pull/2862). |
| `188d0f339` | 2026-06-29 | Bump reqwest to 0.13 (#46) | upstreamed | [#3603](https://github.com/apache/iceberg-rust/pull/3603), on upstream `main` only. |
| `351d1bc7b` | 2026-08-14 | style: cargo fmt row_delta.rs test call sites | present |  |
| `e522dc400` | 2026-09-29 | build: move to DataFusion 55.1 and arrow 59 | superseded | By `7b91b6190`. |
| `95da3b059` | 2026-09-29 | refactor(datafusion): migrate to the DataFusion 55 APIs | present | The base the DataFusion 56 port builds on. |
| `40a070ec5` | 2026-09-29 | build: regenerate Cargo.lock against the pushed fork revisions | superseded | Lockfile only. By `e21643525`, last by `7b91b6190`. |
| `ee2e4a81d` | 2026-09-30 | style: taplo fmt the workspace Cargo.toml | present |  |
| `e21643525` | 2026-09-30 | build: run the tests against the Spice arrow-rs and DataFusion forks | superseded | arrow-rs pin by `6d6216980`, DataFusion pin by `e04e1e59f`, both last by `7b91b6190`. |
| `c9725dff4` | 2026-09-30 | fix(python): build the DataFusion table-provider capsule with PyCapsule::new_with_value | present |  |
| `bb6303568` | 2026-09-30 | chore: regenerate the public API snapshots | present |  |
| `e04e1e59f` | 2026-09-30 | build: pin DataFusion at d98ae645 (spiceai-55-patches, MSRV fix in the unparser) | superseded | By `e530b39d8`, last by `7b91b6190`. |
| `21015e2fd` | 2026-10-01 | ci: unbreak docker-up (backport #3273 RustFS swap and #3174 HMS jar ADD) (#51) | upstreamed | [#3273](https://github.com/apache/iceberg-rust/pull/3273) and [#3174](https://github.com/apache/iceberg-rust/pull/3174), both on upstream `0.11.x`. |
| `6d6216980` | 2026-10-01 | build: pin arrow-rs at 2e2cc330, the merge of spiceai/arrow-rs#29 into spiceai-59 (#52) | superseded | By `7b91b6190`. |
| `e530b39d8` | 2026-10-01 | build: pin DataFusion at 02550cf9, the merge of spiceai/datafusion#243 into spiceai-55 (#53) | superseded | By `504e00cdb`, last by `7b91b6190`. |
| `3e2a14e81` | 2026-10-02 | test(datafusion): cover the factory's one-location check; fix fork branch notes (#54) | present |  |
| `5b3cfaae4` | 2026-10-05 | test(rest): cover SigV4 signing failing without credentials | present |  |
| `3661bba17` | 2026-10-05 | chore: regenerate the public API snapshots | present |  |
| `e02547cb4` | 2026-10-05 | test(rest): add an opt-in SigV4 end-to-end test against AWS Glue | present |  |
| `1232cf4fc` | 2026-10-05 | ci: pin datafusion-python to 52.* and fix a typo flagged by lint | superseded | By `d4548e60c`, which moves the pin to 56. The typo fix stays. |
| `504e00cdb` | 2026-10-05 | build: pin DataFusion at 27351ab0 (55.2.0-rc1, spiceai/datafusion#248) | superseded | By `7b91b6190`. |
| `7735caa2d` | 2026-10-05 | feat(datafusion): expose IcebergTableProvider's catalog and table identifier (#49) | present |  |
| `07226ce51` | 2026-10-10 | fix(datafusion): decode IcebergTableScan batches at the session batch_size | present |  |
| `cfe9899d2` | 2026-10-12 | chore(datafusion): update the public API for IcebergTableScan::execute's context parameter | present |  |
| `a6b07b8b9` | 2026-10-20 | fix(scan): don't project a stale schema after a schema update with no write (#59) | upstreamed | [#2904](https://github.com/apache/iceberg-rust/pull/2904), on upstream `main` only. |
| `1f0744b90` | 2026-10-27 | feat(glue): accept an SdkConfig in GlueCatalogBuilder (#60) | present |  |
| `f34efe39c` | 2026-11-17 | fix(rest): leave successful response bodies out of parse errors (#62) | upstreamed | [#3863](https://github.com/apache/iceberg-rust/pull/3863), and [#3864](https://github.com/apache/iceberg-rust/pull/3864) on upstream `0.11.x` after the merge point. |
| `9aaad84db` | 2026-11-24 | feat(rest): check endpoints that GET /v1/config puts in place of configured ones (#63) | present |  |
| `e346482a8` | 2026-12-08 | fix(rest): renew the OAuth2 token before it expires (#64) | present |  |
