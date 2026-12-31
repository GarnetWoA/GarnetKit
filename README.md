# GarnetKit

Prepare the Microsoft headers and libraries used to build ARM64 Windows
drivers on Linux. For the complete phone setup, follow the
[GarnetWoA installation guide](https://github.com/GarnetWoA/GarnetWoA/blob/main/docs/INSTALL.md).

Install Git, curl, unzip, coreutils, Clang, LLD and LLVM. From this checkout:

```bash
bash setup.sh
```

The script downloads about 200 MB, verifies the pinned NuGet packages and
prepares `wdk/` and `sdk/`. See [SOURCES.txt](SOURCES.txt) and the
[toolchain notes](https://github.com/GarnetWoA/GarnetWoA/blob/main/docs/informes/KMDF_TOOLCHAIN.md).
The Microsoft packages retain their own terms.

## License

Original project code and documentation are available under the [MIT license](LICENSE).
Keep the copyright and permission notices when redistributing copies or substantial portions.
Microsoft headers, libraries and tools are subject to their own terms.
