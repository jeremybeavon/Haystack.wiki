**Configuration**

```xml
<HaystackConfiguration>
  ...
  <CodeCoverage>
    <CodeCoverageFramework>OpenCover</CodeCoverageFramework>
    <CodeCoverageProviderAssembly>Haystack.Diagnostics.CodeCoverage.OpenCover.dll</CodeCoverageProviderAssembly>
    <CodeCoverageFilter>...</CodeCoverageFilter><!-- optional -->
  </CodeCoverage>
</HaystackConfiguration>
```

```xml
<HaystackAnalysisConfiguration>
  ...
  <CodeCoverage>
    <CodeCoverageFramework>OpenCover</CodeCoverageFramework>
    <CodeCoverageAnalysisProviderAssembly>Haystack.Analysis.CodeCoverage.OpenCover.dll</Haystack.Analysis.CodeCoverage.OpenCover>
  </CodeCoverage>
</HaystackAnalysisConfiguration>
```

**How it works: Runner**

1. Load the assembly:

    [HaystackBaseDirectory]\Runner\\[Framework]\Diagnostics\CodeCoverage\\[CodeCoverageFramework]\\[CodeCoverageProviderAssembly]

    The HaystackBaseDirectory, CodeCoverageFramework and CodeCoverageProviderAssembly values are set using the config file.
2. Load the CodeCoverageProviderAttribute assembly attribute. For example:

    ```csharp
[assembly: CodeCoverageProvider(typeof(OpenCoverCoverage))]
    ```

    The type specified by the attribute can implement 2 interfaces: IBeforeTestRun and IAfterTestRun.

    The IBeforeTestRun interface has the following definition:

    ```csharp
public interface IBeforeTestRun
{
        void BeforeTestRun(ITestRunContext testRunContext, ICodeCoverageContext codeCoverageContext);
}
    ```

    The IAfterTestRun interface has the following definition:

    ```csharp
public interface IAfterTestRun
{
        void AfterTestRun(ICodeCoverageContext codeCoverageContext);
}
    ```

    The ITestRunContext interface has the following definition:

    ```csharp
public interface ITestRunContext
{
        string Exe { get; set; }
        string Arguments { get; set; }
        string StandardOutputFile { get; set; }
}
    ```

    The ICodeCoverageContext has the following definition:

    ```csharp
public interface ICodeCoverageContext
{
         string CodeCoverageFilter { get; }
         string OutputDirectory { get; }
}
    ```
3. Call the IBeforeTestRun.BeforeTestRun method if it is implemented.
4. Run the tests.
5. Call the IAfterTestRun.AfterTestRun method if it is implemented.

**How it works: Analyzer**

1. Load the assembly:

    [HaystackBaseDirectory]\Analysis\CodeCoverage\\[CodeCoverageFramework]\\[CodeCoverageAnalysisProviderAssembly]

    The HaystackBaseDirectory, CodeCoverageFramework and CodeCoverageAnalysisProviderAssembly values are set using the config file.
2. Load the CodeCoverageAnalysisProviderAttribute assembly attribute. For example:

    ```csharp
[assembly: CodeCoverageAnalysisProvider(typeof(CodeCoverageAnalysisBuilder))]
    ```

    The type specified by the attribute must implement the interface:

    ```csharp
public interface ICodeCoverageAnalysisProvider
{
        IEnumerable<CodeCoverageAnalysis> AnalyzeCodeCoverage(IHaystackAnalysisConfiguration configuration);
}
    ```
3. Call the ICodeCoverageAnalysisProvider.AnalyzeCodeCoverage method