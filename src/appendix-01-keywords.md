## Appendix A: Keywords

## Apêndice A: Palavras-chave

The following keywords are reserved by the Rust language and may not be used as
identifiers such as names of functions, variables, parameters, struct fields,
modules, crates, constants, macros, static values, attributes, types, traits,
or lifetimes.

As palavras-chave a seguir são reservadas pela linguagem Rust e não podem ser
usadas como identificadores, como nomes de funções, variáveis, parâmetros,
campos de _structs_, módulos, _crates_, constantes, macros, valores estáticos,
atributos, tipos, _traits_ ou tempos de vida (_lifetimes_).

### Keywords Currently in Use

### Palavras-chave atualmente em uso

* `as` - primitive casting, disambiguating the specific trait containing an
  item, or renaming items in `use` and `extern crate` statements
* `as` - conversão primitiva (_casting_), desambiguação da _trait_ específica
  que contém um item ou renomeação de itens em instruções `use` e
  `extern crate`
* `break` - exit a loop immediately
* `break` - sair de um _loop_ imediatamente
* `const` - constant items and constant raw pointers
* `const` - itens constantes e ponteiros brutos (_raw pointers_) constantes
* `continue` - continue to the next loop iteration
* `continue` - continuar para a próxima iteração do _loop_
* `crate` - external crate linkage or a macro variable representing the crate
  in which the macro is defined
* `crate` - ligação com uma _crate_ externa ou variável de macro que representa
  a _crate_ na qual a macro é definida
* `else` - fallback for `if` and `if let` control flow constructs
* `else` - alternativa (_fallback_) para as construções de controle de fluxo
  `if` e `if let`
* `enum` - defining an enumeration
* `enum` - definição de uma enumeração
* `extern` - external crate, function, and variable linkage
* `extern` - ligação com _crate_, função e variável externas
* `false` - Boolean false literal
* `false` - literal booleano falso
* `fn` - function definition and function pointer type
* `fn` - definição de função e tipo de ponteiro para função
* `for` - iterator loop, part of trait impl syntax, and higher-ranked lifetime
  syntax
* `for` - _loop_ sobre iterador, parte da sintaxe de implementação de _trait_ e
  sintaxe de tempo de vida de ordem superior (_higher-ranked lifetime_)
* `if` - conditional branching
* `if` - desvio condicional
* `impl` - inherent and trait implementation block
* `impl` - bloco de implementação inerente e de _trait_
* `in` - part of `for` loop syntax
* `in` - parte da sintaxe do _loop_ `for`
* `let` - variable binding
* `let` - ligação (_binding_) de variável
* `loop` - unconditional, infinite loop
* `loop` - _loop_ incondicional e infinito
* `match` - pattern matching
* `match` - correspondência de padrões (_pattern matching_)
* `mod` - module declaration
* `mod` - declaração de módulo
* `move` - makes a closure take ownership of all its captures
* `move` - faz uma _closure_ assumir a posse (_ownership_) de todas as suas
  capturas
* `mut` - denotes mutability in references, raw pointers, and pattern bindings
* `mut` - denota mutabilidade em referências, ponteiros brutos e ligações de
  padrão (_pattern bindings_)
* `pub` - denotes public visibility in struct fields, `impl` blocks, and modules
* `pub` - denota visibilidade pública em campos de _struct_, blocos `impl` e
  módulos
* `ref` - by-reference binding
* `ref` - ligação por referência
* `return` - return from function
* `return` - retorno de uma função
* `Self` - type alias for the type implementing a trait
* `Self` - alias de tipo para o tipo que implementa uma _trait_
* `self` - method subject or current module
* `self` - sujeito do método ou módulo atual
* `static` - global variable or lifetime lasting the entire program execution
* `static` - variável global ou tempo de vida que dura toda a execução do
  programa
* `struct` - structure definition
* `struct` - definição de estrutura
* `super` - parent module of the current module
* `super` - módulo pai do módulo atual
* `trait` - trait definition
* `trait` - definição de _trait_
* `true` - Boolean true literal
* `true` - literal booleano verdadeiro
* `type` - type alias and associated type definition
* `type` - alias de tipo e definição de tipo associado
* `unsafe` - denotes unsafe code, functions, traits, and implementations
* `unsafe` - denota código, funções, _traits_ e implementações inseguras
  (_unsafe_)
* `use` - import symbols into scope
* `use` - importar símbolos para o escopo
* `where` - type constraint clauses
* `where` - cláusulas de restrição de tipo
* `while` - conditional loop
* `while` - _loop_ condicional

### Keywords Reserved for Future Use

### Palavras-chave reservadas para uso futuro

These keywords do not have any functionality, but are reserved by Rust for
potential future use.

Estas palavras-chave não têm nenhuma funcionalidade, mas são reservadas pelo
Rust para um possível uso futuro.

* `abstract`
* `alignof`
* `become`
* `box`
* `do`
* `final`
* `macro`
* `offsetof`
* `override`
* `priv`
* `proc`
* `pure`
* `sizeof`
* `typeof`
* `unsized`
* `virtual`
* `yield`
