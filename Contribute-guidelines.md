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

## Translation units
Translation units are Roslyn agnostic.