Unit tests for the .NET DS3 SDK are written with [NUnit](http://nunit.org/?p=download).

# Using the GUI Runner

1. First [Build the SDK from Source](./Building-from-Source)
2. Download and install the [NUnit](http://nunit.org/?p=download) test runner.
3. Start the test runner GUI from the start menu.
4. Click File -> Open.
5. Open ds3_net_sdk\TestDs3\bin\Debug\TestDs3.dll or ds3_net_sdk\TestDs3Client\bin\Debug\TestDs3Client.dll depending on whether you want to run the SDK tests or the PowerShell tests.
6. Click the root of the tree to the left.
7. Click Run to run the tests.

## Debugging Tests

1. Open the NUnit GUI test runner and select the appropriate DLL as above.
2. In Visual Studio, click TOOLS -> Attach to Process...
3. Find and select nunit-agent.exe
4. Click "Attach"
5. Click "Run" inside of the NUnit GUI test runner. The Visual Studio debugger will now stop at breakpoints and exceptions.

# Using Visual Studio

Paid editions of Visual Studio also support running NUnit tests inside of the IDE. We're working with Express editions so we can't provide instructions on setting this up, but it is possible.