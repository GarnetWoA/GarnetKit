# GarnetKit

Scripts that prepare the Microsoft headers and libraries used to build ARM64
Windows drivers on Linux. It is the `tools/kmdf_toolchain/` submodule of
[GarnetWoA](https://github.com/GarnetWoA/GarnetWoA) and is used to build the project's drivers for the
Redmi Note 13 Pro 5G. Those builds work and the resulting drivers run on the test phone.

For the complete phone setup, follow the
[installation guide](https://github.com/GarnetWoA/GarnetWoA/blob/main/docs/INSTALL.md); its `./build.sh`
runs `setup.sh` when a driver needs it.

## Build it alone

Install Git, curl, unzip, coreutils, Clang, LLD and LLVM. From this checkout:

```bash
bash setup.sh
```

The script downloads about 200 MB, verifies the pinned NuGet packages and
prepares `wdk/` and `sdk/`. To build the other drivers, name this folder
`GarnetKit` and put it beside their checkouts.

`build.sh` is an optional test that compiles and test-signs `hello.c`. It also
needs `osslsigncode` extracted into `osslsigncode-pkg/`, which `setup.sh` does not
fetch. See [SOURCES.txt](SOURCES.txt) and the
[toolchain notes](https://github.com/GarnetWoA/GarnetWoA/blob/main/docs/informes/KMDF_TOOLCHAIN.md).

## License

Original project code and documentation are available under the [MIT license](LICENSE).
Keep the copyright and permission notices when redistributing copies or substantial portions.
Microsoft headers, libraries and tools are subject to their own terms.
