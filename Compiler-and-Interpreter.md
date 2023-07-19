Java seeks to find a compromise between a purely compiled language (with no portability, like C) and a purely interpreted language (that is significantly slower, like PHP).

***

**Compiler** is a program that reads the entire source written in a high-level language and converts it into the machine or low-level language. It can report error. 

**Interpreter** is designed to translate single instruction line-by-line at runtime and execute them immediately. So it is overall slower than the compiler that takes the whole program at one go, but it is memory efficient.

**JIT**: Just-In-Time compiler is a dynamic compilation, it improves performance by translating chunks of Java bytecode into optimized native code. It does this in the background while the application is running for better performance with some optimizations, C1 (Client-side) / C2 (Server-side).

**AOT**: Ahead-Of-Time compilation, it uses "warming-up period" for improving the startup time of the JVM and the initial performance of programs by creating machine code at compile time. Use jaotc command for compiling.

***

## **Flow**

1. Java compiler (javac) compiles the code and converts into byte code (.class) at compilation time.
2. JVM interprets the byte code and converts into machine level code at runtime, so that it can run on any machine based on its instruction set. The problem is it does not perform any kind of optimization.
3. C1: when interpreter interprets the byte code it uses counter for the same byte code and when the counter reaches the threshold then JIT compiler compiles the codes and save in code cache.
4. C2: after JVM runs for some time, its start collecting statistics in the background how the code is being executed called code profiling. It creates control flow graphs (code paths) and tries to perform optimizations on the hottest code paths.

## GraalVM

JIT replaced with Graal Compiler.

The executable includes the application, the libraries, the JDK and does not run on the Java VM, but includes necessary components like memory management and thread scheduling from a different virtual machine, called "Substrate VM". Substrate VM is the name for the runtime components (like the deoptimizer, garbage collector, thread scheduling etc.). The resulting program has faster startup time and lower runtime memory overhead compared to a Java VM.
