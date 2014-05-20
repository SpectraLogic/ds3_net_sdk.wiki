Unit tests for the .NET DS3 SDK are written with [NUnit](http://nunit.org/?p=download).

# Using the GUI Runner

1. First [Build the SDK from Source](./Building-from-Source)
2. Execute "ds3_net_sdk/packages/NUnit.Runners.{version}/tools/nunit.exe".
3. Click File -> Open.
4. Open ds3_net_sdk\TestDs3\bin\Debug\TestDs3.dll or ds3_net_sdk\TestDs3Client\bin\Debug\TestDs3Client.dll depending on whether you want to run the SDK tests or the PowerShell tests.
5. Click the root of the tree to the left.
6. Click Run to run the tests.

## Debugging Tests

1. Open the NUnit GUI test runner and select the appropriate DLL as above.
2. In Visual Studio, click TOOLS -> Attach to Process...
3. Find and select nunit-agent.exe
4. Click "Attach"
5. Click "Run" inside of the NUnit GUI test runner. The Visual Studio debugger will now stop at breakpoints and exceptions.

# Generating Code Coverage

1. Open a cmd window
2. Run the following commands:
   * cd ds3_net_sdk\TestDs3\bin\Debug

     **or**

     cd ds3_net_sdk\TestDs3Client\bin\Debug
   * runCoverage.bat
   * coverage\index.htm

# Using Visual Studio

Paid editions of Visual Studio also support running NUnit tests inside of the IDE. We're working with Express editions so we can't provide instructions on setting this up, but it is possible.