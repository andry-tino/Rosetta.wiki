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
| For statement             | No           |   12 |
| While statement           | No           |    1 |
| Do while statement        | No           |    1 |
| Variable declaration      | No           |    1 |
| Method invocation         | No           |    1 |
| Variable declaration      | No           |    1 |
| Variable declaration      | No           |    1 |
| Variable declaration      | No           |    1 |
| Variable declaration      | No           |    1 |
| Variable declaration      | No           |    1 |
| Variable declaration      | No           |    1 |
| Variable declaration      | No           |    1 |
| Variable declaration      | No           |    1 |

### Expressions

| C# language feature       | Implemented? | Rank |
| ------------------------- |:------------:| ----:|
| If statement              | Yes          |  100 |
| For statement             | No           |   12 |
| While statement           | No           |    1 |

### Miscellaneous

| C# language feature       | Implemented? | Rank |
| ------------------------- |:------------:| ----:|
| Lambda expressions        | Yes          |  100 |
| LINQ                      | No           |   12 |