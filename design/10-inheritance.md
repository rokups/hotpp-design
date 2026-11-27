# Inheritance

A Cx type can have any number of base types. The bases map directly to C++ inheritance, in the order of the declaration. Each Cx type is a real C++ class with a compatible virtual table. Thus C++ code calls an override directly, and inheritance works in the two directions between Cx and C++.

## What a type can derive from

| Cx declaration | Base types | Reference count |
| --- | --- | --- |
| `class` | Any number of types from Cx or C++. One counted base at most | The count of the counted base. If no base is counted, the compiler adds `Object` |
| `struct` | Any number of types that are not counted | None. A struct is a value |
| `interface` | Any number of interfaces | None |

A base can be a template, and it can name the derived type: `class Follower : Base<Follower>`.

## More than one base

- **Order.** The bases have the order of the declaration. This order gives the C++ layout and the order of construction.
- **One count.** A type can have one counted base at most. A second counted base is a compile error, because the object would have two counts. Two Cx classes are two counted bases, so the other bases must be structs, interfaces, or C++ classes without a count.
- **Names.** If two bases declare a member with the same name, a use of that name is a compile error. A cast to one base, or `base<A>` in the type, selects the member.
- **Overrides.** If two bases declare a virtual method with the same signature, one method of the derived type replaces the two. This is the C++ rule.
- **Same base two times.** If two bases derive from the same type, the object has two parts of that type, as in C++. A conversion to that type is then a compile error. Cx code cannot declare a virtual base in version 1. A C++ type that has virtual bases works without a change.

## Member modifiers

The modifiers are those of C#. Each one has a direct C++ form.

| Cx | Meaning | C++ form |
| --- | --- | --- |
| No modifier | A derived type cannot replace the method | A function that is not virtual |
| `virtual` | A derived type can replace the method | `virtual` |
| `override` | The method replaces a virtual method of a base. The base method must exist with the same signature | `override` |
| `abstract` | The method has no body, and code cannot create an object of the type | `= 0` |
| `sealed` | On an override: no more replacement. On a class: no derived type | `final` |
| `new` | The member hides a base member of the same name on purpose | A new declaration |
| `base.M()` | A call to the base version without virtual dispatch | `Base::M()` |

Two rules are more strict than C#. A member that hides a base member without `new` is a compile error, not a warning. An `override` without a base method is a compile error.

## Construction and destruction

A Cx type follows the C++ order, because it is a C++ class:

1. The base constructors run first, in the order of the declaration. With one base, `: base(arguments)` selects its constructor. With more bases, `base<A>` names each one: `: base<A>(x), base<B>(y)`. You can omit a base that has a constructor without parameters.
2. The field initializers run.
3. The body of the constructor runs.
4. Destruction uses the opposite order: the body of `~T()`, the fields, then the base destructors.

`base<A>` also selects a method: `base<A>.M()` calls the version of base `A` without virtual dispatch. Plain `base.M()` is valid when only one base has the method.

During a constructor or a destructor, a virtual call goes to the type that is under construction, not to the most derived type. This is the C++ rule. It prevents a call into an object part that is not ready. A call to an abstract Cx method at that time throws `InvalidOperationException`.

## Conversions

| Conversion | Rule |
| --- | --- |
| Derived class to its counted base | Implicit. It applies to `T`, `T?`, and `Weak<T>` |
| Derived type to a base that is not counted, which includes an interface | Implicit, as a `ref`, an `out`, or a pointer. The result is a borrow |
| Derived struct to a base, as a value | Compile error. The copy would lose the derived part |
| Base to derived with `(T)x` | A check at run time. It throws `InvalidCastException` |
| Base to derived with `as` or `is` | A check at run time. `as` gives null |
| Base to derived for a C++ type without virtual functions | Only in `unsafe` code, because no check is possible |

## C++ base classes

- `override` replaces each C++ virtual function that is not `final`. The signature is the C++ signature in its Cx form.
- A C++ base of a Cx class must have a virtual destructor. If it has none, the declaration is a compile error. A release through a base pointer would not destroy the Cx part.
- A C++ class that is `final` cannot be a base.
- If the C++ base is not counted, a conversion from the Cx class to the base type is a borrow: a `ref` or a pointer.
- If C++ owns the base type through `std::shared_ptr`, the Cx object converts implicitly to `std.shared_ptr<Base>`. That shared pointer holds one count of the Cx object.
- C++ code can derive from a public Cx class that is not `sealed`. It uses the header that the compiler writes.

## Interfaces

- An `interface` is a class with one compile-time check: each method and property is abstract, and the type has no fields and no constructors.
- The C++ form is a class that has only pure virtual functions and a virtual destructor. A C++ class of that form is the same thing for Cx.
- A class replaces an interface method with `override`, as for each abstract method. In C#, an interface method needs no `override`.
- An interface has no count, because the compiler does not add `Object` to it. A class can thus have any number of interfaces beside its counted base.
- A reference of an interface type is a borrow: `ref I`, `out I`, or `I*`. To keep the object alive, hold a reference of a counted type.
- Version 1 has no default bodies in interfaces and no explicit interface members.

```csharp
interface IDamageable { void Damage(float amount); }

struct Named                                              // a base without a count
{
    public string Name;
    public Named(string name) { Name = name; }
}

abstract class Unit : LogicComponent, IDamageable        // counted C++ base and an interface
{
    protected float health = 100;

    public Unit(Context? context) : base(context) { }     // one base has a constructor to call

    public abstract float Armor();
    public override void Damage(float amount) { health -= amount / Armor(); }   // replaces the interface method
    public override void Update(float timeStep) { }       // replaces a C++ virtual function
}

sealed class Tank : Unit, Named                           // two bases, one count
{
    public Tank(Context? context) : base<Unit>(context), base<Named>("tank") { }

    public override float Armor() { return 4; }
    public override void Damage(float amount) { base<Unit>.Damage(amount * 0.5f); }
}

Unit unit = new Tank(context);
Tank tank = (Tank)unit;            // check at run time
IDamageable* target = unit;        // implicit, a borrow
ref Named named = tank;            // implicit, a borrow
```

