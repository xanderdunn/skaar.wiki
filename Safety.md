Unlike Papyrus, writing an SKSE plugin allows you to do anything you want.  Your power is unlimited, which means it's also extremely easy to break things in Skyrim and to make the game crash.  In Papyrus, when you pass something to a function that doesn't make sense, Papyrus is smart enough to just silently stop executing the script in question.  On the other hand, SKSE plugins operate at a much lower level and do not have any of this safety.  You can easy make the game unstable, destroy user data in the game, and make the game crash if you aren't very careful with your code.  

- Always check that the parameters passed into the function exist:
```c++
void myFunction(StaticFunctionTag* base, TESObjectREFR* pContainerRef) {
    if (!pContainerRef) {
        return;           // This will silently stop executing the function before it tries to do something to nothing
    }
}
```