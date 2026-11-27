# Example

This component derives from a C++ engine class and uses C++ types without bindings. The API names follow rbfx and are for illustration only.

```csharp
using "Urho3D/Scene/LogicComponent.h";
using "Urho3D/Scene/Node.h";
using Urho3D;

sealed class Follower : LogicComponent          // C++ base class with a count. 'sealed' permits direct calls
{
    const nuint MaxTrail = 256;                 // the size type of the C++ container

    Weak<Node> target;                          // back reference: no count, no cycle
    std.vector<Vector3> trail = new();          // C++ template, stored inline
    float speed = 4.0f;

    public Follower(Context? context) : base(context)
    {
        trail.reserve(MaxTrail);                // one allocation for the full trail
    }

    public void SetTarget(Node? node) { target = node; }    // a weak field: takes no count

    public override void Update(float timeStep) // C++ virtual function
    {
        Node? goal = target.Target;             // one owner for the function: one count
        if (goal == null) return;

        Node node = GetNode();                  // from a raw pointer: a null check here, an alive check at each use
        out var pos = node.GetPosition();       // C++ returns const Vector3&; a readonly borrow, no copy
        out var goalPos = goal.GetPosition();   // the same

        Vector3 step = (goalPos - pos).Normalized() * (speed * timeStep);

        if (trail.size() < MaxTrail)
            trail.push_back(pos);               // stores the old position before the node changes

        node.SetPosition(pos + step);           // 'pos' is a stable borrow. It now shows the new position

        foreach (ref Vector3 p in trail)        // borrow of each element, no copy
            p.y_ = 0;
    }

    public void MoveTrail(in Vector3 offset)    // 'in' parameter: the caller makes no copy
    {
        foreach (ref Vector3 p in trail)
            p += offset;
    }

    public Vector3 TrailPoint(nuint index)
    {
        return trail[index];                    // checked index: throws IndexOutOfRangeException
    }
}
```

The example uses five patterns for speed:

- **An owner for a reference with many uses.** `Node? goal = target.Target;` holds one count for the function, and its uses have only the null check. A reference from a raw pointer, such as `node`, has an alive check at each use, and the compiler holds a count during each call.
- **`out` for results.** `out var pos = node.GetPosition();` uses the C++ reference directly. For a small value such as `Vector3`, the gain is small. For a matrix or a container, it removes a full copy.
- **`in` for parameters.** `in Vector3 offset` passes a reference, as `const Vector3&` does in C++.
- **`ref` in loops.** `foreach (ref Vector3 p in trail)` changes the elements in place.
- **No exceptions in the frame loop.** `Update` does a size test. The checked index stays in `TrailPoint`, which throws only when the caller makes an error.

Raw memory access stays possible, but only in `unsafe` code:

```csharp
unsafe void Clear(float* data, int count)
{
    for (int i = 0; i < count; i++)
        data[i] = 0;                            // pointer index needs unsafe
}
```

