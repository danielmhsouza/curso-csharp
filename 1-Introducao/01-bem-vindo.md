# 🎮 Bem-vindo ao Mundo do C#!

## O que é C#?

C# (pronuncia-se "C Sharp") é uma linguagem de programação criada pela Microsoft em 2000.
Pensa nela como a linguagem da *sword master* dos RPGs — poderosa, elegante e versátil.

Ela é **fortemente tipada**, **orientada a objetos** e roda sobre a plataforma **.NET**.

---

## Por que aprender C#?

| Área | Exemplo |
|------|---------|
| 🕹️ **Jogos** | Unity usa C# como linguagem principal |
| 💻 **Desktop** | Apps Windows com WPF ou WinForms |
| 🌐 **Web** | APIs e sites com ASP.NET Core |
| 📱 **Mobile** | Apps iOS/Android com .NET MAUI |
| ☁️ **Cloud** | Integração nativa com Azure |

> **Destaque**: A Riot Games (League of Legends), a Ubisoft e dezenas de outros estúdios usam C# com Unity para criar jogos AAA.

---

## .NET vs C# — Qual a diferença?

Imagine um RPG:
- **.NET** é o *mundo* onde tudo acontece (o runtime, as bibliotecas, o ecossistema)
- **C#** é o seu *personagem* (a linguagem que você escreve para interagir com esse mundo)

```
.NET Runtime (CLR)
├── C#        ← Nossa linguagem
├── F#        ← Linguagem funcional
└── VB.NET    ← Legado
```

---

## O ciclo de vida do seu código

```
Você escreve .cs
      ↓
Compilador Roslyn → IL (Intermediate Language)
      ↓
CLR (Common Language Runtime) executa o IL
      ↓
Resultado na tela!
```

Diferente de C/C++, o código C# não compila direto para código nativo — ele gera um bytecode intermediário que o .NET sabe executar em qualquer sistema operacional.

---

## Versões importantes do C#

| Versão | Ano  | Grande novidade |
|--------|------|-----------------|
| C# 6   | 2015 | Interpolação de strings (`$"..."`) |
| C# 7   | 2017 | Tuples, pattern matching básico |
| C# 8   | 2019 | Nullable reference types |
| C# 9   | 2020 | Records, top-level statements |
| C# 10  | 2021 | Global usings, file-scoped namespaces |
| C# 12  | 2023 | Primary constructors |
| C# 13  | 2024 | Novidades em params, lock e muito mais |

---

## 🗺️ Mapa deste curso

```
[Módulo 1] Introdução & CLI
      ↓
[Módulo 2] Sintaxe básica — variáveis, tipos, operadores
      ↓
[Módulo 3] Controle de fluxo — if/else, switch
      ↓
[Módulo 4] Loops — for, while, foreach
      ↓
[Módulo 5] Métodos
      ↓
[Módulo 6] Arrays e Coleções
      ↓
[Módulo 7] Strings
      ↓
[Módulo 8] Orientação a Objetos (a grande boss fight!)
      ↓
[Módulo 9] Interfaces e Abstração
      ↓
[Módulos 10-16] Tópicos avançados
```

---

## 🎯 Missão do curso

Ao longo das aulas, você vai construir um **jogo de RPG no terminal**, adicionando features a cada módulo:

- Módulo 2: Exibir informações do personagem
- Módulo 4: Sistema de batalha com loops
- Módulo 8: Classes `Heroi`, `Monstro`, `Inventario`
- Módulo 12: Carregar/salvar partidas com JSON

> 💡 **Dica do Mestre**: Cada módulo é como um dungeon. Não precisa matar todos os inimigos de uma vez, mas entenda cada sala antes de avançar!
