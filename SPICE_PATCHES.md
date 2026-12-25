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
`e346482a8` on `spiceai-0.11.0-df-55`. The upstream base is the `0.11.x` release
branch at `051dd9f65`, merged in `fa19f22c1`.

**Loss** says how a missing patch shows up: `silent` means Spice still builds and behaves differently, `build`
means spiceai/spiceai no longer compiles, `none` means Spice does not depend on it. **Guard in spiceai/spiceai** is the
test in that repository that fails when the patch is missing, as defined in its ledger, [`docs/dev/fork_patches.md`](https://github.com/spiceai/spiceai/blob/trunk/docs/dev/fork_patches.md): `compiler` when the
build is the guard, `GAP` when there is none.

| Status | Commits | Meaning |
|---|---|---|
| present | 27 | The change is in this line, and upstream does not have it. |
| upstreamed | 4 | The change is in this line, and upstream has it too. |
| superseded | 8 | A later commit on this line replaces it (a dependency pin, a lockfile, or a rewrite), named beside it. |
| dropped | 1 | Not on this line, with the reason beside it. |

The merges and four of upstream's own 0.10.x release commits (`71c9c5291`, `b882e6365`, `162ce6f34`,
`04ae06bdb`) are not counted.

## Patches

| Patch | Commits | Loss | Guard in spiceai/spiceai | Upstream |
|---|---|---|---|---|
| Row-level deletes: `RowDeltaAction` commits delete files | `7571d72e9`, `18edfd12d`, `c31e9d7bf`, `351d1bc7b` (#28) | build | compiler: `crates/data_components/src/iceberg/delete.rs` calls `row_delta()` | open in another form: [#2203](https://github.com/apache/iceberg-rust/pull/2203) |
| SigV4 signing for REST catalogs on AWS Glue | `c9f1c851f`, `f67e44ca9`, `58bc6e96a`, rewritten in the merge `fa19f22c1` (#55); tests `5b3cfaae4`, `e02547cb4` | build (module), silent (signing) | `a_sigv4_catalog_signs_every_request_it_sends`, with `a_catalog_without_sigv4_sends_no_signature` as its control, in `crates/data_components/src/iceberg/catalog/rest/catalog.rs`; `crates/runtime/src/catalogconnector/iceberg.rs` sets `rest.sigv4-enabled` | upstream has its own version on `main` ([#2660](https://github.com/apache/iceberg-rust/pull/2660)), not in `0.11.x` |
| `LIMIT` is passed to the Parquet reader, so a limited query does not scan the whole table | `17688c5b7`, `c005c8d28` (#19) | silent (performance) | `a_scan_given_a_limit_reads_no_more_rows_than_it_asked_for` in `crates/data_components/src/iceberg/provider.rs`; for distributed scans, `crates/runtime/src/cluster/datafusion/codec/spice_physical_codec.rs` refuses a scan whose limit it cannot carry | partly: the DataFusion layer has the limit ([#2006](https://github.com/apache/iceberg-rust/pull/2006)); this change was closed ([#1673](https://github.com/apache/iceberg-rust/pull/1673)) |
| A table provider can be pinned to a snapshot | `e43f98396` (#45) | silent (wrong data) | `a_scan_pinned_to_a_snapshot_reads_that_snapshot_not_the_current_one` in `crates/data_components/src/iceberg/provider.rs` | a similar change was closed: [#2862](https://github.com/apache/iceberg-rust/pull/2862) |
| A scan decodes batches of the session's `batch_size`, not 1024 rows | `07226ce51`, `cfe9899d2` (#58) | silent (performance) | `a_scan_uses_the_session_batch_size` in `crates/data_components/src/iceberg/provider.rs` | not proposed |
| A scan that is not pinned to a snapshot uses the table's current schema, also after a schema-only commit | `a6b07b8b9` (#59) | silent (query failure) | the `iceberg::schema_only_commit` tests in `crates/runtime/tests/iceberg/schema_only_commit/mod.rs` | merged on `main` ([#2904](https://github.com/apache/iceberg-rust/pull/2904)), not in `0.11.x` |
| `GlueCatalogBuilder::with_sdk_config`: a Glue catalog renews temporary AWS credentials | `1f0744b90` (#60) | build | compiler: `crates/runtime/src/dataconnector/glue.rs` calls it. In this fork: `sdk_config_credentials_are_resolved_per_request` | not proposed |
| Files are planned up front and read in parallel partitions | `d20df4a62` (#43) | silent (performance) | GAP: performance only, no test checks that files are read in parallel | closed without merging: [#2298](https://github.com/apache/iceberg-rust/pull/2298) |
| A successful response that fails to parse is left out of the error, so credentials in it are not shown | `f34efe39c` (#62) | silent (credential exposure) | `a_load_table_answer_that_fails_to_parse_leaves_its_credentials_out_of_the_error` in `crates/data_components/src/iceberg/catalog/rest/catalog.rs`. In this fork, for the token response: `test_a_token_response_that_fails_to_parse_leaves_the_token_out_of_the_error` | merged on `main` ([#3863](https://github.com/apache/iceberg-rust/pull/3863)) and on `0.11.x` after this line's base ([#3864](https://github.com/apache/iceberg-rust/pull/3864)) |
| Endpoints that `GET /v1/config` puts in place of the configured ones are checked first | `9aaad84db` (#63) | silent (credential exposure) | `a_catalog_uri_override_to_an_internal_host_is_refused_without_a_request`, `a_token_endpoint_override_to_an_internal_host_is_refused_without_a_request`, `a_token_endpoint_default_to_an_internal_host_is_refused_without_a_request` and `a_catalog_uri_override_naming_an_internal_host_is_refused_without_a_request` in `crates/runtime/src/catalogconnector/iceberg.rs`. In this fork: `test_endpoint_override_check_is_asked_about_each_changed_endpoint`, `test_endpoint_override_check_refusal_fails_before_any_request_to_the_endpoint` | not proposed |
| The OAuth2 token is renewed before it expires, and a failed early renewal keeps the current one | `e346482a8` (#64) | silent (catalog failure) | `a_catalog_keeps_working_after_its_oauth2_token_expires` in `crates/runtime/src/catalogconnector/iceberg.rs`. In this fork: `test_a_token_due_for_renewal_is_renewed_before_it_expires`, `test_a_failed_renewal_keeps_the_current_token_until_it_expires` | not proposed |
| `IcebergTableProvider::try_new` is public | `555948e24` | build | compiler: `crates/data_components/src/iceberg/provider.rs` calls it | not proposed |
| `IcebergTableProvider::catalog` and `::table_ident` | `7735caa2d` (#49) | build | compiler: `crates/runtime-http/src/v1/iceberg/passthrough.rs` calls both; `an_iceberg_table_read_unchanged_is_served_as_itself` in the same file | not proposed |
| Extended file metadata: only a README whitespace change is left | `b31cd812b` | none | not applicable | not applicable |
| DataFusion 55 and Arrow 59: API changes, version requirements and the pins this workspace is tested with | `aab487e63`, `e522dc400`, `95da3b059`, `40a070ec5`, `e21643525`, `e04e1e59f`, `6d6216980`, `e530b39d8`, `504e00cdb`; test `3e2a14e81` | build (unverified, by reading) | GAP: no ledger row | not proposed; upstream `0.11.x` is on DataFusion 54 and Arrow 58 |
| `reqwest` 0.13 | `188d0f339` (#46) | silent (unverified, by reading): a second `reqwest` version is linked | GAP: no ledger row | merged on `main` ([#3603](https://github.com/apache/iceberg-rust/pull/3603)), not in `0.11.x` |
| Python bindings: the table-provider capsule is built with `PyCapsule::new_with_value` | `c9725dff4` | none (unverified, by reading): Spice does not build the Python bindings | GAP: no ledger row | not proposed |
| CI, formatting and public API snapshots | `21015e2fd` (#51), `1232cf4fc`, `ee2e4a81d`, `bb6303568`, `3661bba17` | none (unverified, by reading): no library code | GAP: no ledger row | `21015e2fd` is [#3273](https://github.com/apache/iceberg-rust/pull/3273) and [#3174](https://github.com/apache/iceberg-rust/pull/3174); the rest is specific to this fork |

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
| `aab487e63` | 2026-06-17 | Upgrade to DataFusion 54 | superseded | By `e522dc400`. |
| `e43f98396` | 2026-06-21 | feat(datafusion): support pinned snapshot reads in IcebergTableProvider (#45) | present | A similar change was closed upstream: [#2862](https://github.com/apache/iceberg-rust/pull/2862). |
| `188d0f339` | 2026-06-29 | Bump reqwest to 0.13 (#46) | upstreamed | [#3603](https://github.com/apache/iceberg-rust/pull/3603), on upstream `main` only. |
| `351d1bc7b` | 2026-08-14 | style: cargo fmt row_delta.rs test call sites | present |  |
| `e522dc400` | 2026-09-29 | build: move to DataFusion 55.1 and arrow 59 | present |  |
| `95da3b059` | 2026-09-29 | refactor(datafusion): migrate to the DataFusion 55 APIs | present |  |
| `40a070ec5` | 2026-09-29 | build: regenerate Cargo.lock against the pushed fork revisions | superseded | Lockfile only. By `e21643525`, last by `504e00cdb`. |
| `ee2e4a81d` | 2026-09-30 | style: taplo fmt the workspace Cargo.toml | present |  |
| `e21643525` | 2026-09-30 | build: run the tests against the Spice arrow-rs and DataFusion forks | superseded | arrow-rs pin by `6d6216980`, DataFusion pin by `e04e1e59f`, last by `504e00cdb`. The patch section it adds stays. |
| `c9725dff4` | 2026-09-30 | fix(python): build the DataFusion table-provider capsule with PyCapsule::new_with_value | present |  |
| `bb6303568` | 2026-09-30 | chore: regenerate the public API snapshots | present |  |
| `e04e1e59f` | 2026-09-30 | build: pin DataFusion at d98ae645 (spiceai-55-patches, MSRV fix in the unparser) | superseded | By `e530b39d8`, last by `504e00cdb`. |
| `21015e2fd` | 2026-10-01 | ci: unbreak docker-up (backport #3273 RustFS swap and #3174 HMS jar ADD) (#51) | upstreamed | [#3273](https://github.com/apache/iceberg-rust/pull/3273) and [#3174](https://github.com/apache/iceberg-rust/pull/3174), both on upstream `0.11.x`. |
| `6d6216980` | 2026-10-01 | build: pin arrow-rs at 2e2cc330, the merge of spiceai/arrow-rs#29 into spiceai-59 (#52) | present |  |
| `e530b39d8` | 2026-10-01 | build: pin DataFusion at 02550cf9, the merge of spiceai/datafusion#243 into spiceai-55 (#53) | superseded | By `504e00cdb`. |
| `3e2a14e81` | 2026-10-02 | test(datafusion): cover the factory's one-location check; fix fork branch notes (#54) | present |  |
| `5b3cfaae4` | 2026-10-05 | test(rest): cover SigV4 signing failing without credentials | present |  |
| `3661bba17` | 2026-10-05 | chore: regenerate the public API snapshots | present |  |
| `e02547cb4` | 2026-10-05 | test(rest): add an opt-in SigV4 end-to-end test against AWS Glue | present |  |
| `1232cf4fc` | 2026-10-05 | ci: pin datafusion-python to 52.* and fix a typo flagged by lint | present |  |
| `504e00cdb` | 2026-10-05 | build: pin DataFusion at 27351ab0 (55.2.0-rc1, spiceai/datafusion#248) | present |  |
| `7735caa2d` | 2026-10-05 | feat(datafusion): expose IcebergTableProvider's catalog and table identifier (#49) | present |  |
| `07226ce51` | 2026-10-10 | fix(datafusion): decode IcebergTableScan batches at the session batch_size | present |  |
| `cfe9899d2` | 2026-10-12 | chore(datafusion): update the public API for IcebergTableScan::execute's context parameter | present |  |
| `a6b07b8b9` | 2026-10-20 | fix(scan): don't project a stale schema after a schema update with no write (#59) | upstreamed | [#2904](https://github.com/apache/iceberg-rust/pull/2904), on upstream `main` only. |
| `1f0744b90` | 2026-10-27 | feat(glue): accept an SdkConfig in GlueCatalogBuilder (#60) | present |  |
| `f34efe39c` | 2026-11-17 | fix(rest): leave successful response bodies out of parse errors (#62) | upstreamed | [#3863](https://github.com/apache/iceberg-rust/pull/3863), and [#3864](https://github.com/apache/iceberg-rust/pull/3864) on upstream `0.11.x` after the merge point. |
| `9aaad84db` | 2026-11-24 | feat(rest): check endpoints that GET /v1/config puts in place of configured ones (#63) | present |  |
| `e346482a8` | 2026-12-08 | fix(rest): renew the OAuth2 token before it expires (#64) | present |  |
