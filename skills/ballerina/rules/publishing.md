# Publishing Rules

Read when the package is a library (no `main` function and no service), or when packing or publishing a package.

- `bal pack` builds the package into `target/bala/`. It must succeed before a library change is done.
- Document every public function, type and class with `#` documentation comments; they become the package's API docs.
- To try the library from another project without publishing it: `bal push --repository=local`, then in the consuming project's `Ballerina.toml` add a `[[dependency]]` with the library's `org`, `name`, `version` and `repository = "local"`.
- Never run `bal push` to Ballerina Central or to a custom repository (defined in `~/.ballerina/Settings.toml`) unless the user asks. A version pushed to Central is public and permanent.
- A release needs a new `version` in `Ballerina.toml`: bump the patch for fixes, the minor for new API, the major for breaking changes.
