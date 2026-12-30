# Blood packages for interFreund

The workspace builds the production sources of eight packages from Blood
0.0.21. The original [lock file](upstream.lock) records each source path,
revision and hash. These hashes identify the upstream packages before local
edits. The [MIT licence](LICENSE) and [third-party notices](../engine/BLOOD-NOTICES.md)
apply to the sources.

The package manifests reference local workspace members. The upstream test
packages and examples are outside this source tree. Local edits cover ownership,
error handling, allocation, integer overflow and compiler diagnostics.

When updating Blood, compare the new sources with the revisions in the lock
file. Recheck the generated bindings in `engine/engine/web/gen_*.blood` for
changes to option records, iterator cleanup and copy declarations. Run
`blood check`, `blood lint` and the test command in the [build instructions](../README.md).
