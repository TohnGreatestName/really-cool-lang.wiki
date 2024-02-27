Welcome to the really-cool-lang wiki!


# Language Overview
I intend for the language to be a strongly statically typed programming language useful for somewhat nontrivial scripting.
Think Java, but without an intermediate bytecode format (out of scope)

## Namespaces
All "units" (constants, functions, structures) are defined as part of a "namespace". The internal state of the runtime holds bytecode forms of the code snippets submitted (henceforth referred to as "chunks") and optimization may be performed by the runtime. The benefit of statically-defined units is that optimizations like function inlining are far easier as a given function in a namespace only has one definition.

## Structures
Structures describe data layout alone. There is no inheritance or any kind of object-orientation. 


## Enumerations
A named sum type. Like a Rust enum or a tagged union in C.

## Classes
Classes allow for object-oriented programming approaches. If a method on a class is declared `virtual` it may be overridden by subclasses.

## Templates/Generics
May consider an implementation IN the case that the core language is completed. 
Likely will operate with monomorphization.


## Basic Data Types

The basic data types are:
* u,i{8,16,32,64} - unsigned or signed integers, overflow is defined
* f{32, 64} - IEEE floating point numbers
* intege` - signed arbitrary-precision integers
* number - arbitrary precision real numbers 
* string - a valid string of UTF-8 characters
* [T] - an array of type `T`
* [K: V] - an associative array with keys of type `K` and values of type `V`
* fn(Args..) -> T - a function pointer with arguments `Args` and return type `T`
* T<sub>1</sub> | T<sub>2</sub> | ... T<sub>n</sub> - an anonymous sum type of `n` different types.
* T? - a possibly-not-present type.
* T@ - either T or an error.

## Unique Operators
* A as B -> B - infallible cast. error conditions will be propagated up automatically.
* A as? B -> B@ - fallible cast. error condition is held in the returned type.
* f"any string" -> format string. syntax similar to Python.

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
        std::print(f"{#args} arguments were given!");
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
        std::print(f"{#args} arguments were given!");
        first_arg_as_number
    };

};
```
