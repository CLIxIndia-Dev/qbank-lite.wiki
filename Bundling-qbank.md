# Scenarios for bundling
If you need a standalone `qbank` executable (for running with [unplatform](https://github.com/CLIxIndia-Dev/unplatform_v2), for example), then you can use `pyinstaller` to create a bundle. This should work with OS X, Windows, or Linux, whatever `pyinstaller` supports. Note that to create a bundle for a platform, you need to run `pyinstaller` on that specific platform. You cannot build Windows bundles on OS X.

# Pyinstaller
There are many hidden imports in `qbank` that need to be declared for `pyinstaller` to include them. The best way to create the bundle is using the included `spec` file.

```
pyinstaller main.spec
```
