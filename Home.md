Welcome to the really-cool-lang wiki!


# Language Overview
I intend for the language to be a strongly statically typed programming language useful for somewhat nontrivial scripting.
Think Java, but without an intermediate bytecode format (out of scope)

## Namespaces
All "units" (constants, functions, structures) are defined as part of a "namespace". The internal state of the runtime holds bytecode forms of the code snippets submitted (henceforth referred to as "chunks") and optimization may be performed by the runtime. The benefit of statically-defined units is that optimizations like function inlining are far easier as a given function in a namespace only has one definition.

## Structures
Structures describe data layout alone. There is no inheritance or any kind of object-orientation. Value objects alone, a move is a copy.

## Enumerations
A named sum type. Like a Rust enum or a tagged union in C.

## Classes
Classes allow for object-oriented programming approaches. If a method on a class is declared `virtual` it may be overridden by subclasses.
Classes operate with object semantics.

## Templates/Generics
May consider an implementation IN the case that the core language is completed. 
Likely will operate with monomorphization.

# Value-passing Semantics
Types with "value" semantics are copied to all destinations they are written to. 
Types with "object" semantics are shared between all destinations they are written to. (implemented either with automatic reference counting OR a tracing garbage collection system - still undecided.)

If a type with "object" semantics is contained within one with "value" semantics, it retains its properties. Consider "object" types to be, in effect, pointers.

## Basic Data Types

The basic data types are, with their semantics:
* u,i{8,16,32,64} - value - unsigned or signed integers, overflow is defined
* f{32, 64} - value - IEEE floating point numbers
* integer - value - signed arbitrary-precision integers
* number - value - arbitrary precision real numbers 
* string - object - a valid string of UTF-8 characters
* [T] - object - an array of type `T`
* [K: V] - object - an associative array with keys of type `K` and values of type `V`
* fn(Args..) -> T - object - a function pointer with arguments `Args` and return type `T`
* T<sub>1</sub> | T<sub>2</sub> | ... T<sub>n</sub> - value - an anonymous sum type of `n` different types.
* T? - value - a possibly-not-present type.
* T@ - value - either T or an error.

T?, T@ and the anonymous sum type all have "value" semantics due to the behavior of "object" types held within "value" structures.

## Unique Operators
* A as B -> B - infallible cast. error conditions will be propagated up automatically.
* A as? B -> B@ - fallible cast. error condition is held in the returned type.
* f"any string" -> format string. syntax similar to Python.
* defer (expr) - run `expr` at the end of the current scope, no matter if it completed successfully.
* defer (expr) { block } - like `defer` however creates a new scope.

I intend to have defer for easy destructors, imagine a case like:
```
let file = std::open("file.txt");
defer (file.close()) {
    let data = file.read_all();
    do_stuff(data);
};
```

## Error Handling

Undecided. Exceptions are reasonably nice to program with but make reasoning about control flow within the compiler more annoying. 
A solution like Rust or functional languages with an Either/Result sum type with first-class support in the language may be nicer.

# A theoretical code snippet.

```
namespace my_cool_namespace {

    fn main(args: [string]) -> i32 {
        let first_arg: string = args[1];
        let first_arg_as_number_or_error: i32@ = first_arg as? i32;
        let first_arg_as_number: i32 = release (first_arg_as_number_or_error) else (error) {
            std::panic(error);
        };
        std::println(f"{#args} arguments were given!");
        first_arg_as_number
    };

};
```

Instead of the `T@` denoting a type-or-error and having `as` and `as?` as the different casts,
I might try having `as` return the value or error & `into` be the infallible variant. The return value would also be different anonymous sum types for whatever is being called, rather than a blanket `T@` type.

For example:
```
namespace my_cool_namespace {

    fn main(args: [string]) -> i32 {
        let first_arg: string = args[1];
        let first_arg_as_number_or_error: i32 | IntegerParseError = first_arg as i32;
        let first_arg_as_number: i32 = release (first_arg_as_number_or_error) else (error: IntegerParseError) {
            std::panic(error);
        };
        std::println(f"{#args} arguments were given!");
        first_arg_as_number
    };

};
```
