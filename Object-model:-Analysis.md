This is the object model for analysis:

```
IHaystackAnalysis
  CodeCoverageAnalysis : IEnumerable<ICodeCoverageAnalysis>
    PassingCoverageFile : ICodeCoverageFile
    FailingCoverageFile : ICodeCoverageFile
  MethodCallTraceFileAnalysis : IEnumerable<IMethodCallTraceFileAnalysis>
    FileName : string
    PassingMethodCallTrace : IMethodCallTrace (See Object models: Method calls)
    FailingMethodCallTrace : IMethodCallTrace (See Object models: Method calls)
  HaystackMethods : IEnumerable<IHaystackMethod>
  HaystackMethodsWithRefactoring : IHaystackMethodsWithRefactoring

ICodeCoverageFile
  FileName : string
  ClassFiles : IEnumerable<ICodeCoverageClassFile>

ICodeCoverageClassFile
  FileName : string
  Classes : IEnumerable<ICodeCoverageClass>

ICodeCoverageClass
  NamespaceName : string
  ClassName : string
  Methods : IEnumerable<ICodeCoverageMethod>
  NestedClasses : IEnumerable<ICodeCoverageNestedClass>
  File : ICodeCoverageClassFile

ICodeCoverageNestedClass
  ClassName : string
  Methods : IEnumerable<ICodeCoverageMethod>
  NestedClasses : IEnumerable<ICodeCoverageNestedClass>
  Class : ICodeCoverageClass

ICodeCoverageMethod
  CodeCoverageMethodId : int
  MethodName : string
  MethodParameters : IEnumerable<ICodeCoverageMethodParameter>
    Modifier : ParameterModifier (Enum of None, Ref, Out)
    ParameterType : string
    ParameterName : string
  ReturnType : string
  HasCodeCoverage : bool
  Lines : IEnumerable<ICodeCoverageLine>
    Line : string
    LineNumber : int
    Coverage : int
  Class : ICodeCoverageClass
  NestedClass : ICodeCoverageNestedClass

IHaystackMethod
  ClassName : string
  MethodName : string
  MethodParameters : IEnumerable<IHaystackMethodParameter>
    Modifier : ParameterModifier (Enum of None, Ref, Out)
    ParameterType : string
    ParameterName : string
  CodeCoverageDifference : CodeCoverageMethodDifferenceType
  PassingCodeCoverageMethod : ICodeCoverageMethod
  FailingCodeCoverageMethod : ICodeCoverageMethod
  PassingMethodCalls : IEnumerable<IMethodCall> (See Object models: Method calls)
  FailingMethodCalls : IEnumerable<IMethodCall> (See Object models: Method calls)
  SourceControlLineChanges : IEnumerable<ISourceControlLineChange>
    Line : int
    Revision : ISourceControlRevision
    
ISourceControlRevision
  Revision : string
  Author : string
  ChangeDate : DateTime

CodeCoverageMethodDifferenceType (Enum)
  NoData
  NoCoverage,
  IdenticalCodeCoverage,
  CodeCoverageDifferentAndTextIdentical,
  CodeCoverageDifferentAndTextDifferent,
  PassingCodeCoverageMethodMissing,
  FailingCodeCoverageMethodMissing
```