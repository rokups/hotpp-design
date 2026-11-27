# Properties

Cx has the properties of C#. A property is a pair of functions with the syntax of a field. Only Cx code declares a property: the importer never makes one from C++ functions.

| Topic | Rule |
| --- | --- |
| Syntax | The C# syntax: automatic properties, `get` and `set` bodies, `=>` bodies, `static`, `virtual`, and indexers |
| C++ `GetX()` and `SetX()` | They stay two methods. No name rule and no note changes them into a property |
| Compiled form | Two C++ member functions, `get_Speed()` and `set_Speed(value)`. C++ code calls them through the header that the compiler writes |
| Overrides | A property can be `virtual`, `abstract`, or an interface member between Cx types. To replace a C++ virtual function, override the function |
| Borrows | A property is not a storage location. You cannot make a `ref`, an `out`, or a pointer to it |
| Struct values | A `get` gives a copy. A write to a member of that copy is a compile error, as in C# |

To show a C++ pair as a property, write the property explicitly in a Cx class:

```csharp
class Follower : LogicComponent
{
    Weak<Node> target;

    public Follower(Context? context) : base(context) { }

    public float Speed { get; set; } = 4.0f;          // automatic property

    public Vector3 Position                           // explicit property on a C++ pair
    {
        get => GetNode().GetPosition();
        set => GetNode().SetPosition(value);
    }

    public bool HasTarget => target.Target != null;   // read only
}

follower.Speed += 1;                    // calls get, then set
follower.Position = new(0, 1, 0);       // calls set
follower.Position.x_ = 5;               // compile error: 'Position' gives a copy
Vector3 p = node.GetPosition();         // a C++ pair stays two methods
```

