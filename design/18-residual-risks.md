# Residual risks

The design does not close these five risks. The first two can cause a crash in safe code.

1. **Change through an alias.** The stale rule sees only calls through the named source variable. A second reference to the same container can change it while a borrow is alive.
2. **C++ code that breaks a trust assumption.** Example: a function keeps a borrowed pointer, and no note records this. A second example: C++ stores a raw pointer to a class object, the object goes away, and Cx reads the pointer later.
3. **Data races.** The compiler does not prevent them. Reference counts are safe between threads, but object contents are not.
4. **Reference cycles.** A cycle causes a leak, not a crash. The debug runtime reports the objects that are alive at exit.
5. **Faults inside C++ code.** A stack overflow or a bad access in C++ code does not become an exception.

