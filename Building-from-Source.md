# Building from Source (Modern SDK)

The modernized DS3 .NET SDK uses the standard `dotnet` CLI, making it easy to build across Windows, Linux, and macOS.

## Prerequisites
* [.NET SDK 8.0 or 10.0+](https://dotnet.microsoft.com/download)
* (Optional) [Mono](https://www.mono-project.com/download/stable/) - Required only if you want to build or run tests against the `net451` target on Linux/macOS.

## Building the Solution

To build the entire solution (all projects and all target frameworks):

```bash
dotnet build
```

To build a specific project (e.g., the core SDK):

```bash
dotnet build Ds3/Ds3.csproj
```

## IDE Support
You can open `ds3_net_sdk.sln` in:
* **JetBrains Rider** (Recommended for cross-platform development)
* **Visual Studio 2022+**
* **VS Code** with the C# Dev Kit

---
Looking for legacy v5.4.0 instructions? See [Legacy Building from Source](./Legacy-Building-from-Source).
