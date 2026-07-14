# Building the DS3 SDK NuGet Package (Modern SDK)

The modernized SDK is configured to generate the NuGet package automatically during build if configured, or manually via the `dotnet pack` command.

## Building the Package

To create the NuGet package (.nupkg) containing all target frameworks:

```bash
dotnet pack Ds3/Ds3.csproj -c Release
```

The resulting package will be located in `Ds3/bin/Release/`.

## Local NuGet Feed

To test the package locally:
1. Create a directory for your local feed.
2. Copy the generated `.nupkg` to that directory.
3. Add the directory as a source in NuGet:
   ```bash
   dotnet nuget add source /path/to/your/local/feed --name LocalDS3
   ```

---
Looking for legacy v5.4.0 instructions? See [Legacy Building the NuGet Package](./Legacy-Building-the-DS3-SDK-NuGet-package).
