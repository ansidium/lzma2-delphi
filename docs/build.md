# Build and test

Use Windows with Delphi 13.2 (RAD Studio 37.0), the Win32 and Win64 target platforms, VCL, and PowerShell 5.1 or newer.

Run both commands from the repository root.

```powershell
.\build.ps1 -Platform Win64 -OutputRoot .\build\win64
.\build.ps1 -Platform Win32 -OutputRoot .\build\win32
```

Choose a fresh output directory for each build. Use `-Target CLI` or `-Target GUI` to build one tool. Use `-DelphiRoot` when RAD Studio is installed outside its default location.

`build.ps1` compiles `tools/Lzma2.dpr` and `tools/Lzma2_GUI.dpr`. The executables go in `bin` under the output directory. Logs, maps, and compiler objects stay under that directory too. The IDE projects are in `tools`.

Applications that use the codec can add `src` to their unit search path. The CLI and GUI link the Delphi codec into the executables.

## DPM package

The [package specification](../Ansidium.Lzma2.dspec) includes the Pascal units and include files for both Windows targets. DPM uses `13.0` as the compiler identifier for Delphi 13.2. The package version for the `v26.06` release is `26.6.0`.

```powershell
dpm pack .\Ansidium.Lzma2.dspec '-o=.\build\dpm'
```

`dpm pack` produces one `.dpkg` for both platforms. To test it before publishing, substitute its file path for `Ansidium.Lzma2` in the [installation command](../README.md#delphi-api). If your regular DPM profile has already installed the gallery-signed package, use a fresh test profile for the unsigned local build. DPM remembers the repository signature across installations.

For each new release, update `metadata.version` and `metadata.repositoryCommit` together. Publish the tested file with `dpm push <file.dpkg> -source=DPM` using the gallery's `DPM_API_KEY` environment variable.

## Tests

```powershell
.\tests\run-ci.ps1 -Mode inner
.\tests\install-qa-tools.ps1
.\tests\run-ci.ps1 -Mode quick -RequireExternalTools $true -PerformanceWorkRoot C:\lzma2-qa
```

`inner` runs the Win64 DUnitX suite without external compression tools. `quick` also builds the Win64 tools, checks compatibility, and validates the test artifacts. The SDK and XZ reference tools are pinned in [tests/qa-tools.json](../tests/qa-tools.json). Use an owned scratch directory for the test work root.

See [release acceptance](release-acceptance.md) for the release and soak tiers and [performance](performance.md) for the benchmark procedure.
