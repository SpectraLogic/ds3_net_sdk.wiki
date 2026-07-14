# Running Unit Tests (Modern SDK)

The unit tests are written with NUnit and can be run using the `dotnet test` command.

## Running Tests via CLI

To run all tests in the solution for all target frameworks:

```bash
dotnet test
```

To run tests for a specific target framework (e.g., .NET 10.0):

```bash
dotnet test --framework net10.0
```

To run tests for the legacy .NET Framework 4.5.1 (requires Mono on Linux/macOS):

```bash
dotnet test --framework net451
```

## Running Tests in IDE
* **Rider:** Use the "Unit Tests" tool window. It will automatically detect all tests for all targets.
* **Visual Studio:** Use "Test Explorer".

---
Looking for legacy v5.4.0 instructions? See [Legacy Running Unit Tests](./Legacy-Running-Unit-Tests).
