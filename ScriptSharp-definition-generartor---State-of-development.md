This page illustrates the current state of art of **Rosetta ScriptSharp Definition Generator** with respect to the features which should be developed.

# Supported areas
The project support the generation of definition files. Types that are emitted and features are listed below.

## Emitted types

| C# language feature       | Implemented? | Rank |
| ------------------------- |:------------:| ----:|
| Class declaration         | Yes          |  100 |
| Interface declaration     | Yes          |  100 |
| Enum declaration          | Yes          |   80 |
| Delegate declaration      | No           |   50 |
| Struct declaration        | No           |   10 |

With the following subfeatures:

| C# language feature       | Implemented? | Rank |
| ------------------------- |:------------:| ----:|
| Nested types              | No           |  100 |

## Output generation
The following features are supported:

| C# language feature                     | Implemented? | Rank |
| --------------------------------------- |:------------:| ----:|
| Definition bundle generation            | Yes          |  100 |
| Single file definition generation       | Yes          |  100 |
| Multiple file definitions generation    | Yes          |  100 |
| MSBuild integration                     | Yes          |  100 |
| Definition generation from project file | Partly       |   40 |