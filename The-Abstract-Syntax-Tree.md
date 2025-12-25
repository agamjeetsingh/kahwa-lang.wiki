# Constructing AST Nodes
Builder pattern

# KahwaFile

# Decl

This is the base class for all declaration nodes listed below. It has these fields:
```cpp
// simplified
struct Decl {
    const std::string name; // Name of the declaration
    const std::vector<ModifierNode> modifiers; // Modifiers of the declaration

    const SourceRange nameSourceRange; // Source range of the name
    const SourceRange bodyRange; // Source range of the whole declaration
};
```
On the AST level, all declarations (even local variables) can have modifiers. The semantics of whats valid or not is checked by the semantic phase. Top-level declarations usually may have visiblity specifiers (`private`, `public` etc.), class members can also have modality modifiers (`final`, `abstract` etc.) and local variables may be `static`. The source ranges of the modifiers is stored in the ModifierNode.

# ClassDecl

# FieldDecl

# MethodDecl

# Modifier and ModifierNode
`Modifier` is an enum that applies to all declarations (`Decl`s). 

# TypedefDecl

This AST node represents a typedef. Syntax for a typedef is "typedef <referredType> <alias>;". Other than `Decl`, it has these extra fields:
```cpp
// simplified
struct TypedefDecl : Decl {
    const SourceRange typedefSourceRange; // source range of the keyword "typedef"
    TypeRef* const referredType;
};
```
The alias name is stored as the `name` in Decl. As an example, we can construct "private typedef int myInt;" as
```cpp
TypedefDeclBuilder("myInt", TypeRefBuilder("int").build()).with(Modifier::PRIVATE).build();
```

# TypeRef

This AST node represents the reference to a type like `int` or `A<T>`. It contains these fields:
```cpp
// simplified
struct TypeRef {
    const std::string identifier;
    const std::vector<TypeRef*> args;
    const std::vector<Variance> variances;
    const SourceRange nameSourceRange;
    const SourceRange bodyRange;
};
```
As an example, `MyClass<out T, U>` would get parsed as a `TypeRef` with identifier `"MyClass"`, args a list of TypeRef with the first one having identifier "U", and no args or variances, the second one with identifier "T" and no args or variances, and variances being `{Variance::COVARIANT, Variance::INVARIANT}`. An invariant that must be maintained is `args.size() == variances.size()`. With the builder class, this is simply 
```cpp
TypeRefBuilder("MyClass").with(TypeRefBuilder("T").build(), Variance::COVARIANT).with(TypeRefBuilder("U").build()).build();
```