# Memory model

Owners make lifetime automatic. Borrows have four compiler rules that keep them in a short, checked scope.

## Owner rules

1. An owner keeps its target alive. No operation in safe code makes an owner invalid.
2. Reference counts free class objects. A destructor (`~T()`) runs immediately, in a known order. Thus the `using` statement and finalizers are not necessary.
3. Reference counts do not free cycles. Use `Weak<T>` for back references, for example a link to a parent. `Weak<T>.Target` gives a `T?`.
4. The count of `Object` is atomic. A C++ counted base uses its own count.

## Borrow rules

1. **No escape.** A borrow cannot be a field, a static, an array element, or a lambda capture. A method can return a borrow only if it comes from `this` or from a `ref` parameter. These are the C# rules for `ref`.
2. **Pin.** If a borrow comes through a class reference, the compiler holds a hidden strong reference to that object. The compiler releases it after the last use of the borrow.
3. **Stale.** A call to a member that is not `readonly` on the source of a borrow makes the borrow stale. An assignment to the source does the same. A use of a stale borrow is a compile error. A stable borrow is the exception: it never becomes stale.
4. **No silent borrow.** The declaration selects the form. `var x = f()` copies the value. `ref var x = f()` is a borrow that permits writes. It is a compile error if the source is readonly. `out var x = f()` is a readonly borrow. A local borrow is always `ref` or `out`, also when its source is a field or a local. If `f()` gives a value and not a borrow, `out var x = f()` keeps the temporary value alive for the scope. `var` stands only for the type. The right side has no `ref` and no `out`, because the declaration states the borrow one time.

```csharp
std.vector<int> list = new();
foreach (ref int x in list)
{
    x += 1;               // OK: writes through the borrow
    list.push_back(x);    // compile error: the call makes the loop borrow stale
}
```

### Stale and stable borrows

The stale rule exists because a call can free the target of a borrow. It is not necessary when the target cannot go away.

| Borrow | After a call that can change the source | Reason |
| --- | --- | --- |
| Stable | Valid. Its value can change | The target is a part of the source object, and the pin rule keeps that object alive |
| Not stable | Stale. A use is a compile error | The call can free or move the target |

A borrow is stable when the compiler can prove that its target is a part of the source object:

- a field access in Cx code
- the result of an inline C++ function whose body returns a field. Clang has the body
- a result that has a `stable` note

All other borrows are not stable. The C++ form of the result does not decide this. A `const T&` can point to memory that a later call frees, for example the result of `front()` on a vector.

The compiler finds stale borrows with the definite assignment analysis of C#. A stale borrow is in the same state as a moved local. An assignment to a pointer makes it valid again. A `ref` or `out` local cannot get a new target, so it stays stale.

```csharp
// C++: const Vector3& GetPosition() const { return position_; }   // inline: stable
//      const Bone&    GetBone(int index) const;                    // no body: not stable
//      Bone*          FindBone(int id);

out var pos = node.GetPosition();
node.SetPosition(target);
Use(pos);                        // OK: 'pos' is stable and shows the new position

out var bone = skeleton.GetBone(0);
skeleton.SetNumBones(8);         // 'bone' is now stale
Use(bone);                       // compile error: 'bone' is stale

Bone* p = skeleton.FindBone(1);
skeleton.SetNumBones(4);         // 'p' is now stale
p = skeleton.FindBone(1);        // 'p' is valid again
```

### Who meets the borrow rules

Ordinary code does not meet the borrow rules. Three levels keep the rules out of the way:

1. **A plain declaration is a copy.** `var pos = node.GetPosition();` has no link to `node` and cannot become stale. This is the default, and it is always correct.
2. **The compiler removes the copy when it is safe.** It uses a borrow internally if the code does not write the local, and no code can change the source before the last use of the local. The behavior stays that of a copy.
3. **`ref` and `out` are a request.** They guarantee that no copy occurs. Only these declarations, and `foreach` with `ref` or `out`, can become stale. The error message names the call that made the borrow stale. It offers two corrections: a copy, or a different order of the statements.

A copy of a small value, for example a `Vector3`, is as fast as a borrow. `out` is for a large value, for example a matrix, a string, or a container.

## Moves

- A temporary moves automatically.
- `std.move(x)` moves a local. After the move, `x` is unassigned. The definite assignment rule of C# then rejects each use of `x` until you assign it again.

## Parameters and lambdas

- `ref`, `in`, and `out` parameters work as in C#.
- A lambda captures locals through a shared, counted closure, as in C#. A captured `this` is a strong reference.

`in` and `out` give the direction of the data. `in` occurs only on a parameter: the data goes to the callee. `out` on a parameter has the C# meaning: the callee writes the variable of the caller. `out` on a result or a local is the readonly borrow: the data goes to the reader.

`out var x` thus has two uses, and the position tells which one applies. As an argument, `TryGet(key, out var v)` declares a variable of the caller, and code can write it. As a declaration, `out var pos = f();` is a readonly borrow.

## Unsafe code

`unsafe` permits these operations:

- pointer arithmetic and pointer index
- pointer casts, which include a cast from `void*`
- pointer fields
- access to union fields
- access to a class object that C++ stores by value
- calls to C++ pointer and proxy operators without a safety contract
- calls to functions that the notes file marks as unsafe

