A list of debug tools we have

# AssertHelper
A static class with methods used for asserting things

## AssertHelper.IsSetInEditor
Checks to make sure an object has been set in the editor on debug builds
```cs
[Conditional("DEBUG")]
public static void IsSetInEditor<T>(T obj, UnityEngine.Object context) where T : class
```
`T` - The type of object that is being checked  
`obj` - The object that is being checked  
`context` - The unity object where the object being checked should have been set  

### How to use it
Make sure to include `using SwordAndBored.Utilities.Debug`, then
If your `MonoBehaviour` has an awake function (this could also be checked in a start or later function)
```cs
class MyClass : MonoBehaviour
{
    public var editorSetVariable;

    void Awake()
    {
        // Your code
        AssertHelper.IsSetInEditor(editorSetVariable, this);
        // Rest of code
    }
}
```
If your MonoBehaviour doesn't have a start or awake function but you want to check it at that time
```cs

class MyClass : MonoBehaviour
{
    public var editorSetVariable;

#if DEBUG
    void Awake()
    {
        AssertHelper.IsSetInEditor(editorSetVariable, this);
    }
#endif
}
```