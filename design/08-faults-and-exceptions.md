# Faults and exceptions

Each fault in safe Cx code is a compile error or an exception.

| Fault | Result |
| --- | --- |
| Null access | `NullReferenceException` |
| Index out of range | `IndexOutOfRangeException` |
| Bad cast `(T)x` | `InvalidCastException` |
| Integer division by zero | `DivideByZeroException` |
| Integer overflow | Wraps, as in C#. In a `checked` block: `OverflowException` |
| Memory allocation failure | `OutOfMemoryException` |
| Stack overflow in Cx code | `StackOverflowException`, from a limit check at function entry |
| Read of an unassigned or moved local | Compile error |
| Escape of a borrow | Compile error |
| Use of a dead weak reference | `Weak<T>.Target` gives null. A use of a reference to an object that is gone throws `NullReferenceException` |
| C++ exception | You catch it by its C++ type |

Index checks apply to Cx arrays and `Span<T>`. For the standard C++ containers, which include `std.string`, the importer sends `[]` to the checked access function. Other containers get the same check through the notes file.

`(T)x`, `as`, and `is` use C++ run-time type information for class types.

Cx uses the C++ exception mechanism. There is one exception system, not two:

- `Exception` is the Cx name for `std::exception`. `Message` gives the text of `what()`.
- Where C++ has an equal exception type, the C# name is an alias. `IndexOutOfRangeException` is `std::out_of_range`. `OutOfMemoryException` is `std::bad_alloc`. `InvalidCastException` is `std::bad_cast`.
- Each Cx exception type derives from `Exception`. Thus C++ code can catch a Cx exception, and Cx code can catch a C++ exception.
- An exception type is a struct. `throw new E()` throws a value. `catch (E e)` binds `e` as a readonly borrow.
- `catch` without a type catches all C++ exceptions.

