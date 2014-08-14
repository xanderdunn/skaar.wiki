Now that you've settled into the development environment and you have a plugin that both compiles and runs in Skyrim, it's time to get familiar with what SKSE makes available to you and program away in C++.

- SKSE has C++ classes available for most Papyrus objects.  You can take a look at them in skse\GameReferences.cpp
- If there already exists a function listed [here](http://www.creationkit.com/Category:SKSE) that does something similar to what you're trying to do or works on the same type of objects, it's worth finding the corresponding Papyrus*.cpp file in the project and looking at the source to see how it works.  
- You might find yourself wanting to use Bethesda's native Papyrus functions in your SKSE plugin.  For example, you might want to call `AddItem` on an `ObjectReference`.  However, only a very limited set of the vanilla native Papyrus functions are available from within an SKSE plugin.  The ones that are available you'll be able to find defined in skse\GameReferences.h.  Some functions, like `AddItem`, are very complicated and hence difficult to decode so that we can call them in SKSE.  You'll have to stick with calling these functions in Papyrus, or find a lower level way of doing the same thing in your SKSE code.  All of the lines that look like this are bits of the Skyrim binary that haven't been decoded:
```c++
virtual void	Unk_5C(void);
```

#### Common SKSE syntax
- Many classes have a `Create` function defined on them.  This function is used to create a new instance of that class.  Example:
```c++
// The EntryData class in GameExtraData.h has a Create() function:
static EntryData * Create(TESForm * item, UInt32 count);

// To use it in my code:
#include "skse\GameExtraData.h"
ExtraContainerChanges::EntryData *newData = ExtraContainerChanges::EntryData::Create(i->first, i->second);
```
- Many classes have a `Visit` function defined on them.  This function is used for iterating through every element of that class.