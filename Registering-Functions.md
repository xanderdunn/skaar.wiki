Once you've written a function in SKSE, you'll have to register it if you want to access it from within Papyrus.  Because every function you might want to register will have a different number of parameters, SKSE has several different functions to register functions with various numbers of parameters.  

- The first parameter must be a subclass of ?.  Use StaticFunctionTag if it has no base class.
- Can the return value be anything but void?

Function with 0 parameters
```c++
float myFunction(StaticFunctionTag *base);
// ... Register function elsewhere in code:
registry->RegisterFunction(
		new NativeFunction0<StaticFunctionTag, float>("myFunction", "MyClass", MyClassNamespace::myFunction, registry));
```
In Papyrus:
```lua
float Function myFunction() global native
```

***

Function with 1 parameter
```c++
void my1ParamFunction(StaticFunctionTag *base, float f);
registry->RegisterFunction(
		new NativeFunction1<StaticFunctionTag, void, float>("my1ParamFunction", "MyClass", MyClassNamespace::my1ParamFunction, registry));
```
In Papyrus:
```lua
Function my1ParamFunction(float f) global native
```

***

Function with 2 parameters
```c++
void my2ParamFunction(StaticFunctionTag *base, float f, double d);
registry->RegisterFunction(
		new NativeFunction2<StaticFunctionTag, void, float, double>("my2ParamFunction", "MyClass", MyClassNamespace::my2ParamFunction, registry));
```
In Papyrus:
```lua
Function my2ParamFunction(float myFloat, double myDouble) global native
```

***

Function with 3 parameters
```c++
void my3ParamFunction(StaticFunctionTag* base, int n, float f, double d);
registry->RegisterFunction(
		new NativeFunction3 <StaticFunctionTag, void, float, double, int>("my3ParamFunction", "MyClass", myClassNamespace::my3ParamFunction, registry));
```
```lua
Function my3ParamFunction(int n, float myFloat, double myDouble) global native
```

***

Function with 4 parameters
```c++
void my4ParamFunction(StaticFunctionTag *base, float f1, double d, int n, float f2);
	registry->RegisterFunction(
		new NativeFunction4 <StaticFunctionTag, void, float, double, int, float>("my4ParamFunction", "MyClass", MyClassNamespace::my4ParamFunction, registry));
```
```lua
Function my4ParamFunction(float f1, double d, int n, float f2) global native
```

***

Function with 5 parameters
```c++
void my5ParamFunction(StaticFunctionTag *base, float f1, double d1, int n, float f2, double d2);
registry->RegisterFunction(
		new NativeFunction5<StaticFunctionTag, void, float, double, int, float, double>("my5ParamFunction", "MYClass", myClassNamespace::my5ParamFunction, registry));
```
```lua
Function my5ParamFunction(float f1, double d, int n, float f2, double d2) global native
```

### Notes
- The first parameter in your function must be the base class that your function belongs to.  In all of the above examples, `StaticFunctionTag` represents a function that has no base class.  In the SKSE functions, you can see examples of function that have a base class of `TESObjectREFR` or `TESSoulGem`.  A function with base type `StaticFunctionTag` will be a `global` function in Papyrus.  It will be called stand-alone: `MyGlobalFunction(param1, param2, ...)`.  A function that has a base class will be a `local` function in Papyrus, meaning it's called like `MyCustomObject.MyLocalFunction(param1, param2, ...)`
- The above register functions go in a dedicated function with signature `void papyrusObjectReference::RegisterFuncs(VMClassRegistry* registry)` inside your class.  This function is called in your main.m to register the functions.  See [[Getting Started]].
- `MyClass` is the name of the class that these functions will be defined inside in Papyrus.
`MyClassNamespace` is the namespace you defined in C++ that contains the chosen function. Example:
```c++
namespace myClassNamespace {
void myFunction () {
}
}
```

### Troubleshooting
- Make sure that your function's declaration in your .h file matches the definition in your .cpp file.  Otherwise, compilation will fail.
- If you're always getting a return value of None for your function, look in the Papyrus logs for mention of your function.  It might say, "Native static function MyFunction does not match existing signature on linked type MyPluginScript. Function will not be bound."  This indicates that the function declaration you wrote in your Papyrus script does not match how you declared it in your SKSE plugin.  Double check them.

### To Do
- It would make sense that NativeFunction6 is used to register a function with 7 parameters, but why is it used to register `CreateEnchantment` in PapyrusWornObject.cpp, a function that has 7 parameters?
- For some reason having a function with a return type `int` wouldn't compile for me?