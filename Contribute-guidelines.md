If you want to contribute to Rosetta, you are more than welcome :) 

Apart from following the same code style, please mind the key design principles described here when editing existing components and writing new ones.

## Architectural overview
Rosetta is designed to implement a stacked structure:

```
+-------------+
| Translation |
+------+------+
       ^
       |
+------+------+
| AST Walking |
+-------------+
```

- Namespace `Rosetta.AST` contains all necessary API for interacting with the Roslyn syntax tree and walk them. This namespace contains types which depend directly on Roslyn.
- Namespace `Rosetta.Translation` contains all translation units. Those are components which are responsible for rendering/emitting TypeScript code given basic inputs.

### A closer look
There is another thin layer in the stack actually:

```
      +-------------+
      | Translation |
      +------+------+
             ^
             |
+------------+-------------+    +-------+
|Translation unit factories+---->Helpers|
+------------+-------------+    +-------+
             ^
             |
      +------+------+
      | AST Walking |
      +-------------+
```

- Namespace `Rosetta.AST.Factories` groups factory types which are responsible for implementing the strategies necessary to give proper inputs to translation units when walking C# ASTs.
- Namespace `Rosetta.AST.Helpers` contains classes which deal with Roslyn syntax nodes and extract all the meaningful information to build a translation unit.

**Main flow** AST walkers are responsible for walking the tree. When a node of interest is inspected, then the walker will use a factory to generate the translation unit translating that node. The factory will take advantage of helpers to extract from the Roslyn syntax node all the necessary data to feed to the translation unit being created. 

### Translation flow
The way translation is performed is depicted in the following sequence diagram:

![Translation flow](https://github.com/andry-tino/Rosetta/blob/master/doc/TranslationFlow.png)

## Translation units
Translation units are used to create the target syntax structure in TypeScript and are provided with parent/child capabilities towards other translation units in order to define a target AST. They also have the capabilities necessary to produce the output string flow representing the final TypeScript code.

**Important** Translation units are Roslyn agnostic.

## AST walkers
They walk the Roslyn syntax tree in order to generate a corresponding tree of translation units which maps the C# syntax into a TypeScript one.