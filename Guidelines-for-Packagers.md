- We have switched to semantic versioning (Issue [#335](https://github.com/att/ast/issues/335)), so set correct version number for your package to ensure that upgrade path in your distro will not break.

- While doing builds you can keep API tests disabled by doing `meson -Dbuild-api-tests=false` to ensure faster builds.

For reference check spec files under [packaging](https://github.com/att/ast/tree/master/packaging) directory.