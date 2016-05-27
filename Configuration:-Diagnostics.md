This is the structure of the Haystack runner configuration file.

**Without documentation**
```xml
<?xml version="1.0" encoding="utf-8" ?>
<HaystackConfiguration>
  <HaystackBaseDirectory></HaystackBaseDirectory>
  <OutputDirectory></OutputDirectory>
  <Runner>
    <RunnerFramework></RunnerFramework>
    <RunnerFrameworkVersion></RunnerFrameworkVersion>
    <RunnerExe></RunnerExe>
    <AssemblyToTest></AssemblyToTest>
    <RunnerArguments><RunnerArguments>
    <RunnerArgumentProvider>
      <AssemblyFile></AssemblyFile>
      <Type></Type>
    </RunnerArgumentProvider>
    <RunnerInitializers>
      <Type>
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </RunnerInitializers>
    <HaystackAddinName></HaystackAddinName>
    <InitializeTestFramework>
      <Type>
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </InitializeTestFramework>
    <InitializeTestSuite>
      <Type>
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </InitializeTestSuite>
    <CleanUpTestSuite>
      <Type>
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </CleanUpTestSuite>
    <InitializeTestMethod>
      <Type>
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </InitializeTestMethod>
    <CleanUpTestMethod>
      <Type>
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </CleanUpTestMethod>
  </Runner>
  <CodeCoverage>
    <CodeCoverageFramework></CodeCoverageFramework>
    <CodeCoverageFilter></CodeCoverageFilter>
  </CodeCoverage>
  <Interception>
    <InterceptionFramework></InterceptionFramework>
    <InterceptionFrameworkVersion></InterceptionFrameworkVersion>
  </Interception>
  <StaticAnalysis>
    <StaticAnalysisProvider></StaticAnalysisProvider>
      <AssemblyFile></AssemblyFile>
      <Type></Type>
    </StaticAnalysisRunner>
    <Name></Name>
    <IncludedItems>
      <Item></Item>
    </IncludedItems>
    <ExcludedItems>
      <Item></Item>
    </ExcludedItems>
  </StaticAnalysis>
</HaystackConfiguration>
```

**With documentation**
```xml
<?xml version="1.0" encoding="utf-8" ?>
<HaystackConfiguration>
  <HaystackBaseDirectory></HaystackBaseDirectory><!-- Required. Relative to the
    path of the config file. -->
  <OutputDirectory></OutputDirectory><!-- Required. Relative to the
    path of the config file. -->
  <Runner><!-- Required -->
    <RunnerFramework></RunnerFramework><!-- Required. Corresponds to a directory in the
      [HaystackBaseDirectory]\Runner\[Framework]\ directory. -->
    <RunnerFrameworkVersion></RunnerFrameworkVersion><!-- Required. Corresponds to a
      directory in the RunnerFramework directory. -->
    <RunnerExe></RunnerExe><!-- Required. The exe file to run.
      Must be in the RunnerFrameworkVersion. -->
    <AssemblyToTest></AssemblyToTest><!-- This is currently used for NUnit 3 support.
       It rewrites the assembly and adds an assembly attribute. This is used to
       inject functionality into the test. This currently might have issues
       with strongly named test assemblies. -->
    <RunnerArguments><RunnerArguments><!-- The arguments to pass to the RunnerExe. -->
    <RunnerArgumentProvider><!-- A type reference to a class that implements
      IRunnerArgumentsProvider. -->
      <AssemblyFile></AssemblyFile>
      <Type></Type>
    </RunnerArgumentProvider>
    <RunnerInitializers><!-- A type reference to
      a class that implements IRunnerInitializer. This runs before the
      RunnerExe starts. -->
      <Type><!-- There can be more than one of these. -->
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </RunnerInitializers>
    <HaystackAddinName></HaystackAddinName><!-- A DLL that in the following directory:
      [HaystackBaseDirectory]
        Runner
          [Framework]
            [RunnerFramework]
              [RunnerFrameworkVersion]
                HaystackAddinInitializer
      The assembly must contain a RunnerFrameworkInitializerAttribute assembly attribute.
      Defaults to Haystack.Runner.[RunnerFramework].Initializer.dll.
      This is currently used for NUnit 3 support. It rewrites the assembly and
      adds an assembly attribute. This is used to inject functionality into the test. -->
    <InitializeTestFramework><!-- Type references to classes that implement
      IInitializeTestFramework. This is run in the test runner process
      before any test has run. -->
      <Type><!-- There can be more than one of these. -->
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </InitializeTestFramework>
    <InitializeTestSuite><!-- Type references to classes that implement
      IInitializeTestSuite. This is run in the test runner process
      before a test suite is run. -->
      <Type><!-- There can be more than one of these. -->
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </InitializeTestSuite>
    <CleanUpTestSuite><!-- Type references to classes that implement
      ICleanUpTestSuite. This is run in the test runner process
      after a test suite has run. -->
      <Type><!-- There can be more than one of these. -->
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </CleanUpTestSuite>
    <InitializeTestMethod><!-- Type references to classes that implement 
      IInitializeTestMethod. This is run in the test runner process
      before a test method is run. -->
      <Type><!-- There can be more than one of these. -->
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </InitializeTestMethod>
    <CleanUpTestMethod><!-- Type references to classes the implement
      ICleanUpTestMethod. This is run in the test runner process
      after a test method has run. -->
      <Type><!-- There can be more than one of these. -->
        <AssemblyFile></AssemblyFile>
        <Type></Type>
      </Type>
    </CleanUpTestMethod>
  </Runner>
  <CodeCoverage><!-- There can be more than one of these. -->
    <CodeCoverageFramework></CodeCoverageFramework><!-- Required. Corresponds to a
      directory in the
      [HaystackBaseDirectory]\Runner\[Framework]\Diagnostics\CodeCoverage directory. -->
    <CodeCoverageProviderAssembly></CodeCoverageProviderAssembly><!-- Required. A DLL
      in the CodeCoverageFramework directory that contains a
      CodeCoverageProviderAttribute assembly attribute. -->
    <CodeCoverageFilter></CodeCoverageFilter><!-- The filter of assemblies
      to run code coverage on. The format of this is dependent on the
      code coverage framework used. -->
  </CodeCoverage>
  <Interception><!-- There can be more than one of these. -->
    <InterceptionFramework></InterceptionFramework><!-- Required. Corresponds to a
      directory in the
      [HaystackBaseDirectory]\Runner\[Framework]\Diagnostics\Interception directory. -->
    <InterceptionFrameworkVersion></InterceptionFrameworkVersion><!-- Required.
      Corresponds to a directory in the InterceptionFramework directory. -->
  </Interception>
  <StaticAnalysis><!-- There can be more than one of these. -->
    <StaticAnalysisProvider></StaticAnalysisProvider><!-- Required. Corresponds to a
      directory in the
      [HaystackBaseDirectory]\Runner\[Framework]\Diagnostics\StaticAnalysis directory. -->
    <StaticAnalysisRunner><!-- Required. A type reference to a class that implements
      the IStaticAnalysis interface. -->
      <AssemblyFile></AssemblyFile>
      <Type></Type>
    </StaticAnalysisRunner>
    <Name></Name><!-- Identifies this static analysis. -->
    <IncludedItems><!-- The items to include in the analysis. -->
      <Item></Item><!-- There can be more than one of these. -->
    </IncludedItems>
    <ExcludedItems><!-- The items to exclude from the analysis. -->
      <Item></Item><!-- There can be more than one of these. -->
    </ExcludedItems>
  </StaticAnalysis>
</HaystackConfiguration>
```