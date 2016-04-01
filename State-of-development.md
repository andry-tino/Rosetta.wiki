This page illustrates the current state of art of Rosetta with respect to the features which should be developed.

# Features
Rosetta implements different features which can be divided into categories:

- Syntax constructs translation
- Files and projects handling
- .NET native types handling
- ScriptSharp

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

| C# language feature       | Implemented? | Rank |
| ------------------------- |:------------:| ----:|
| If statement              | Yes          |  100 |
| For statement             | No           |   12 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |
| While statement           | No           |    1 |

### Miscellaneous

| C# language feature       | Implemented? | Rank |
| ------------------------- |:------------:| ----:|
| Lambda expressions        | Yes          |  100 |
| LINQ                      | No           |   12 |