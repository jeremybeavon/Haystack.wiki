This is the  object model for method calls:

```
IMethodCallTrace
  Description : string
  MethodCallThreads : IEnumerable<IMethodCallThreadTrace>
    ThreadId : int
    MethodCalls : IEnumerable<IMethodCall>
  Objects : IEnumerable<IObjectInstance>
  Types : IEnumerable<IObjectType>

IMethodCall
  MethodCallId : int
  DeclaringType : IObjectType
  Instance : IObjectInstance
  MethodName : string
  Parameters : IEnumerable<IMethodParameter>
    ParameterType : IObjectType
    ParameterName : string
    Modifier : ParameterModifier (Enum of None, Ref, Out)
    Value : IValue
    OutputValue : IValue
  PropertyType : PropertyType (Enum of None, Get, Set)
  ReturnType : IObjectType
  IValue : ReturnValue
  MethodCalls : IEnumerable<IMethodCall>
  CalledBy : IMethodCall

IObjectType
  AssemblyName : string
  TypeName : string

IObjectInstance
  Type : IObjectType

IValue
  RawValue : string
  Object : IObjectInstance
```