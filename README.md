# 🎮 Cronograma do Curso de C# — Do Iniciante ao Avançado

> **Tema:** RPG / Dungeon (Arthas, Jaina, Thrall, Sylvanas, Goblins, Dungeons)
> **Público:** Alunos iniciantes a intermediários
> **Idioma:** Português (pt-BR)

---

## 🗺️ Mapa do Curso

```
Módulo 1  → Introdução
Módulo 2  → Sintaxe
Módulo 3  → Controle de Fluxo
Módulo 4  → Loops
Módulo 5  → Métodos
Módulo 6  → Arrays e Coleções
Módulo 7  → Strings
Módulo 8  → Orientação a Objetos
Módulo 9  → Interfaces e Abstração
Módulo 10 → Exceções
Módulo 11 → LINQ
Módulo 12 → Delegates, Lambdas e Eventos
Módulo 13 → Async e Tasks
Módulo 14 → C# Moderno
Módulo 15 → I/O e JSON
```

---

## 📚 Módulos em Detalhe

### 🟢 Módulo 1 — Introdução *(Nível: Iniciante)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-bem-vindo.md](1-Introducao/01-bem-vindo.md) | O que é C#, .NET, histórico, roadmap do curso |
| [02-command-line.md](1-Introducao/02-command-line.md) | dotnet CLI, `dotnet new`, `dotnet run`, NuGet |
| [03-primeiro-programa.md](1-Introducao/03-primeiro-programa.md) | Console, cores, top-level statements |

---

### 🟢 Módulo 2 — Sintaxe *(Nível: Iniciante)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-variaveis.md](2-Sintaxe/01-variaveis.md) | Declaração, `var`, const, escopo, convenções |
| [02-tipos-de-dados.md](2-Sintaxe/02-tipos-de-dados.md) | int, double, string, bool, char, conversões |
| [03-operadores.md](2-Sintaxe/03-operadores.md) | Aritméticos, lógicos, ternário, bitwise |
| [04-comentarios.md](2-Sintaxe/04-comentarios.md) | `//`, `/* */`, XML docs `///`, `#region` |

---

### 🟢 Módulo 3 — Controle de Fluxo *(Nível: Iniciante)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-if-else.md](3-Controle-de-Fluxo/01-if-else.md) | if/else if/else, ternário, null checks |
| [02-switch.md](3-Controle-de-Fluxo/02-switch.md) | Switch clássico, switch expression, padrões |
| [03-random-e-logica.md](3-Controle-de-Fluxo/03-random-e-logica.md) | Random, crítico, tabelas de loot, seeds |

---

### 🟢 Módulo 4 — Loops *(Nível: Iniciante)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-for.md](4-Loops/01-for.md) | Anatomia do for, loops aninhados, mapa |
| [02-while-do-while.md](4-Loops/02-while-do-while.md) | while, do-while, game loop, validação |
| [03-foreach.md](4-Loops/03-foreach.md) | foreach, LINQ Select com índice, inventário |
| [04-break-continue.md](4-Loops/04-break-continue.md) | break, continue, labels aninhados |

---

### 🟡 Módulo 5 — Métodos *(Nível: Básico)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-metodos.md](5-Metodos/01-metodos.md) | Anatomia, void vs retorno, parâmetros default |
| [02-parametros-avancados.md](5-Metodos/02-parametros-avancados.md) | ref, out, params, in, named arguments |
| [03-sobrecarga.md](5-Metodos/03-sobrecarga.md) | Overloading vs parâmetros opcionais |
| [04-recursao.md](5-Metodos/04-recursao.md) | Recursão, base case, StackOverflow, iteração |

---

### 🟡 Módulo 6 — Arrays e Coleções *(Nível: Básico)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-arrays.md](6-Arrays-e-Colecoes/01-arrays.md) | Arrays 1D/2D, Range `[0..3]`, Array methods |
| [02-list.md](6-Arrays-e-Colecoes/02-list.md) | List\<T\>, Add/Remove/Find, Sort, capacidade |
| [03-dictionary.md](6-Arrays-e-Colecoes/03-dictionary.md) | Dictionary\<K,V\>, TryGetValue, iteração |
| [04-outras-colecoes.md](6-Arrays-e-Colecoes/04-outras-colecoes.md) | Stack, Queue, HashSet — quando usar cada um |

---

### 🟡 Módulo 7 — Strings *(Nível: Básico)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-manipulacao.md](7-Strings/01-manipulacao.md) | Imutabilidade, interpolação, Trim/Split/Replace |
| [02-stringbuilder.md](7-Strings/02-stringbuilder.md) | StringBuilder, performance, relatórios |
| [03-regex.md](7-Strings/03-regex.md) | Regex, validação, parsing, replace |

---

### 🟠 Módulo 8 — Orientação a Objetos *(Nível: Intermediário)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-classes-objetos.md](8-POO/01-classes-objetos.md) | Classes, campos, métodos, `new`, `this` |
| [02-encapsulamento-propriedades.md](8-POO/02-encapsulamento-propriedades.md) | Encapsulamento, get/set, static, access modifiers |
| [03-heranca.md](8-POO/03-heranca.md) | Herança, `base`, `virtual`/`override`, `sealed` |
| [04-polimorfismo.md](8-POO/04-polimorfismo.md) | Polimorfismo, `abstract`, late binding |
| [05-construtores.md](8-POO/05-construtores.md) | Construtores, chaining, object initializers, `required` |
| [06-records.md](8-POO/06-records.md) | Records, igualdade por valor, `with`, record struct |

---

### 🟠 Módulo 9 — Interfaces e Abstração *(Nível: Intermediário)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-interfaces.md](9-Interfaces/01-interfaces.md) | Interfaces, contratos, polimorfismo via interface |
| [02-classes-abstratas.md](9-Interfaces/02-classes-abstratas.md) | Classes abstratas, Template Method, abstract vs virtual |
| [03-generics.md](9-Interfaces/03-generics.md) | Generics, `T`, constraints `where`, repositório genérico |

---

### 🟠 Módulo 10 — Exceções *(Nível: Intermediário)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-try-catch-finally.md](10-Excecoes/01-try-catch-finally.md) | try/catch/finally, hierarquia, `when`, TryXxx pattern |
| [02-excecoes-customizadas.md](10-Excecoes/02-excecoes-customizadas.md) | Criando exceções próprias, hierarquia de domínio |

---

### 🟠 Módulo 11 — LINQ *(Nível: Intermediário)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-linq-intro.md](11-LINQ/01-linq-intro.md) | Where, Select, OrderBy, Count, Sum, First, Any, All |
| [02-linq-avancado.md](11-LINQ/02-linq-avancado.md) | SelectMany, Join, GroupJoin, Zip, Aggregate, lazy eval |

---

### 🔴 Módulo 12 — Delegates, Lambdas e Eventos *(Nível: Avançado)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-delegates-e-lambdas.md](12-Delegates-Lambda-Eventos/01-delegates-e-lambdas.md) | Action, Func, Predicate, lambdas, closures, eventos |

---

### 🔴 Módulo 13 — Async e Tasks *(Nível: Avançado)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-async-await.md](13-Async/01-async-await.md) | async/await, Task, WhenAll, WhenAny, CancellationToken |

---

### 🔴 Módulo 14 — C# Moderno *(Nível: Avançado)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-pattern-matching.md](14-CSharp-Moderno/01-pattern-matching.md) | Property, positional, list patterns, `and`/`or`/`not` |
| [02-nullable-types.md](14-CSharp-Moderno/02-nullable-types.md) | `?`, `?.`, `??`, `??=`, `!`, null analysis |
| [03-extension-methods.md](14-CSharp-Moderno/03-extension-methods.md) | Extension methods, extendendo tipos nativos e LINQ |
| [04-tuples.md](14-CSharp-Moderno/04-tuples.md) | ValueTuple, deconstrução, Deconstruct customizado |
| [05-csharp-moderno.md](14-CSharp-Moderno/05-csharp-moderno.md) | Top-level, global usings, file-scoped NS, primary ctors |

---

### 🔴 Módulo 15 — I/O e JSON *(Nível: Avançado)*

| Arquivo | Conteúdo |
|---------|----------|
| [01-leitura-escrita-arquivos.md](15-IO-e-JSON/01-leitura-escrita-arquivos.md) | File, StreamReader/Writer, paths, sistema de save |
| [02-json.md](15-IO-e-JSON/02-json.md) | System.Text.Json, serialização, atributos, save JSON |

---

## 🎯 Sugestão de Cronograma

| Semana | Módulos | Foco |
|--------|---------|------|
| 1 | 1–3 | Fundamentos: sintaxe, fluxo, variáveis |
| 2 | 4–5 | Loops e métodos |
| 3 | 6–7 | Coleções e strings |
| 4–5 | 8 | Orientação a objetos (bloco maior) |
| 6 | 9–10 | Interfaces, abstração, exceções |
| 7 | 11–12 | LINQ e delegates |
| 8 | 13–15 | Async, C# moderno, I/O |

---

## 📝 Convenções do Curso

- **Personagens recorrentes:** Arthas (Guerreiro), Jaina (Maga), Thrall (Xamã), Sylvanas (Arqueira)
- **Inimigos:** Goblin, Orc, Troll, Dragão, Boss
- **Conceitos do jogo:** HP, Mana, XP, Level, Dungeon, Inventário, Drop, Batalha
- **Exercícios:** 4 por arquivo — fácil, médio, difícil, desafio
- **Dicas:** `> 💡 **Dica:**` para sugestões, `> ⚠️` para avisos
