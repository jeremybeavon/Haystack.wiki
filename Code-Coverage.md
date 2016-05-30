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

**How it works**

1. Load the assembly:

    [HaystackBaseDirectory]\Runner\\[Framework]\Diagnostics\CodeCoverage\\[CodeCoverageFramework]\\[CodeCoverageProviderAssembly]

    The HaystackBaseDirectory, CodeCoverageFramework and CodeCoverageProviderAssembly values are set using the config file.
2. Load the CodeCoverageProviderAttribute assembly attribute. For example:

    ```csharp
[assembly: CodeCoverageProvider(typeof(OpenCoverCoverage))]
    ```

    This type can implement 2 interfaces: IBeforeTestRun and IAfterTestRun.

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