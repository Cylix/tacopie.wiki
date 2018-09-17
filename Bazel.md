# Compiling with Bazel
Note: Bazel 0.16.1 under Linux was used when adding [Bazel](https://bazel.build) support.

```bash
# Build the optimized version with bazel
bazel build --config=opt //...
# You can run tests with
bazel test --config=opt //...
```

Statically and dynamically linked libraries can now be found in `bazel-bin`.

# Customizing compilation and installation
Please refer to [this page of the wiki](https://github.com/Cylix/tacopie/wiki/Compilation-and-installation-options).  Note that when using you can pass the precomipler flags to the compiler by using the `copts` attribute of `cc_library`.
