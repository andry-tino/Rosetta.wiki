This page illustrates the current state of art of Rosetta with respect to the features which should be developed.

# Features
Rosetta implements different features which can be divided into categories:

- Syntax constructs translation
- Files and projects handling
- .NET native types handling
- ScriptSharp

**Attention** All features are enumerated according to Roslyn node types.

## Translating C# language syntax nodes
Rosetta has the ability to translate C# language constructs into corresponding/alternative TypeScript ones.

### Type declarations

| C# language feature       | Implemented? | Rank |
| ------------------------- |:------------:| ----:|
| Class declaration         | Yes          |  100 |
| Interface declaration     | Yes          |  100 |
| Enum declaration          | No           |   80 |
| Struct declaration        | No           |   10 |
| Delegate declaration      | No           |   10 |

With the following subfeatures:

| C# language feature       | Implemented? | Rank |
| ------------------------- |:------------:| ----:|
| Subclassing               | Yes          |  100 |
| Interface implementation  | Yes          |  100 |
| Interface extension       | No           |   80 |

### Statements

| C# language feature       | Implemented? | Rank |
| ------------------------- |:------------:| ----:|
| If statement              | Yes          |  100 |
| For statement             | No           |   60 |
| While statement           | No           |   40 |
| Do while statement        | No           |   40 |
| Variable declaration      | Yes          |  100 |
| Method invocation         | Yes          |   80 |
| Return statement          | Yes          |   80 |
| Throw statement           | Yes          |   40 |
| Try catch statement       | No           |   40 |
| Break/continue statements | Yes          |   10 |
| ForEach statement         | No           |   40 |
| Switch statement          | No           |   10 |
| Labeled statement         | No           |   10 |
| Unsafe statement          | No           |    5 |
| Lock statement            | No           |    5 |
| Yield statements          | No           |    5 |

### Expressions

| C# language feature                         | Implemented? | Rank |
| ------------------------------------------- |:------------:| ----:|
| Anonymous function expression               | Out of scope |  100 |
| Anonymous method expression                 | Out of scope |   12 |
| Anonymous object creation expression        | Out of scope |    1 |
| Array creation expression                   | No           |    1 |
| Arrow expression clause                     | Out of scope |    1 |
| Assignment expression                       | Yes          |    1 |
| Await expression                            | Out of scope |    1 |
| Base expression                             | Yes          |    1 |
| Binary expression                           | Yes          |    1 |
| Checked expression                          | Out of scope |    1 |
| Conditional access expression               | No           |    1 |
| Conditional expression                      | No           |    1 |
| Default expression                          | Out of scope |    1 |
| Element access expression                   | No           |    1 |
| Element binding expression                  | No           |    1 |
| Implicit array creation expression          | No           |    1 |
| Initializer expression                      | No           |    1 |
| Instance expression                         | No           |    1 |
| Interpolated string expression              | Out of scope |    1 |
| Invocation expression                       | Yes          |    1 |
| Lambda expression                           | Out of scope |    1 |
| Literal expression                          | Yes          |    1 |
| Make ref expression                         | Out of scope |    1 |
| Member access expression                    | No           |    1 |
| Member binding expression                   | No           |    1 |
| Object creation expression                  | No           |    1 |
| Omitted array size expression               | No           |    1 |
| Parenthesized expression                    | Out of scope |    1 |
| Parenthesized lambda expression             | Out of scope |    1 |
| Postfix unary expression                    | Yes          |    1 |
| Query expression                            | Out of scope |    1 |
| Ref type expression                         | Out of scope |    1 |
| Ref value expression                        | Out of scope |    1 |
| Simple lambda expression                    | Out of scope |    1 |
| Sizeof expression                           | No           |    1 |
| Stack allocation array creation expression  | Out of scope |    1 |
| This expression                             | Yes          |    1 |
| Typeof expression                           | No           |    1 |

### Miscellaneous

| C# language feature       | Implemented? | Rank |
| ------------------------- |:------------:| ----:|
| Lambda expressions        | Yes          |  100 |
| LINQ                      | No           |   12 |