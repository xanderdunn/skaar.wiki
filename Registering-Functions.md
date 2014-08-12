Once you've written a function in SKSE, you'll have to register it if you want to access it from within Papyrus.  Because every function you might want to register will have a different number of parameters, SKSE has several different functions to register functions with various numbers of parameters.  

Function with 1 parameter
```c++
int my1ParamFunction(float f);
// ... Register function elsewhere in code:
registry->RegisterFunction(
		new NativeFunction0<float, int>("my1ParamFunction", "MyClass", MyClassNamespace::my1ParamFunction, registry));
```

Function with 2 parameters
```c++
void my2ParamFunction(int n, float f);
registry->RegisterFunction(
		new NativeFunction1<int, void, float>("my2ParamFunction", "MyClass", MyClassNamespace::my2ParamFunction, registry));
```

Function with 3 parameters
```c++
void my3ParamFunction(int n, float f, double d);
registry->RegisterFunction(
		new NativeFunction2<int, void, float, double>("my3ParamFunction", "MyClass", MyClassNamespace::my3ParamFunction, registry));
```

Function with 4 parameters
```c++
void my4ParamFunction(int n1, float f, double d, int n2);
registry->RegisterFunction(
		new NativeFunction3 <int, void, float, double, int>("my4ParamFunction", "MyClass", myClassNamespace::my4ParamFunction, registry));
```

Function with 5 parameters
```c++
void my5ParamFunction(int n1, float f1, double d, int n2, float f2);
	registry->RegisterFunction(
		new NativeFunction4 <int, void, float, double, int, float>("my5ParamFunction", "MyClass", MyClassNamespace::my5ParamFunction, registry));
```

Function with 6 parameters
```c++
void my6ParamFunction(int n1, float f1, double d1, int n2, float f2, double d2);
registry->RegisterFunction(
		new NativeFunction5<int, void, float, double, int, float, double>("my6ParamFunction", "MYClass", myClassNamespace::my6ParamFunction, registry));
```


### Notes
- SKSE does not have a function to register a function with 0 parameters.  You could simply give your function a dummy parameter that takes any int and doesn't use it.
- `NativeFunction6`, `NativeFunction7`, `NativeFunction9`, and `NativeFunction10` do not occur in SKSE's code.  
- The first parameter is always the first thing inside the `<>` of `NativeFunction`.  Next is always the return type, and after that are all other parameters.
- The above register functions go in a dedicated function with signature `void papyrusObjectReference::RegisterFuncs(VMClassRegistry* registry)` inside your class.  This function is called in your main.m to register the functions.  See [[Getting Started]]
- Function with no parameters that returns something
```c++
int myFunction();
// Register it:
```
- `MyClass` is the name of the class that these functions will be defined inside in Papyrus.
`MyClassNamespace` is the namespace you defined in C++ that contains the chosen function. Example:
```c++
namespace myClassNamespace {
void myFunction () {
}
}
```

### To Do
- It would make sense that NativeFunction6 is used to register a function with 7 parameters, but why is it used to register `CreateEnchantment` in PapyrusWornObject.cpp, a function that has 7 parameters?