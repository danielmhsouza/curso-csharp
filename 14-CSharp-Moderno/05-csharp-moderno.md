# 🏗️ C# Moderno — Top-Level, Global Usings e File-Scoped Namespaces

## Top-Level Statements (C# 9+)

Elimina o `class Program` e `static void Main()` — o código começa diretamente:

```csharp
// Antes (C# 8 e anteriores) — muito boilerplate
using System;

namespace MeuJogo
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Bem-vindo ao Dungeon!");
        }
    }
}

// Agora (C# 9+) — direto ao ponto!
Console.WriteLine("Bem-vindo ao Dungeon!");
```

### O que ainda funciona com top-level?

```csharp
// Argumentos de linha de comando — ainda disponível via `args`
if (args.Length > 0)
    Console.WriteLine($"Olá, {args[0]}!");

// Código síncrono e assíncrono
await Task.Delay(100);
Console.WriteLine("Pronto!");

// Funções locais e classes depois das instruções top-level
void IniciarJogo() => Console.WriteLine("Jogo iniciado!");
IniciarJogo();

class Heroi { public string Nome { get; set; } = ""; }
var arthas = new Heroi { Nome = "Arthas" };
```

---

## Global Using (C# 10+)

Declara `using` uma vez, vale para **todos os arquivos** do projeto:

```csharp
// GlobalUsings.cs — arquivo separado (convenção)
global using System;
global using System.Collections.Generic;
global using System.Linq;
global using System.Text;
global using System.Threading.Tasks;

// Ou no .csproj — ainda mais automático:
// <ImplicitUsings>enable</ImplicitUsings>
// Isso adiciona usings comuns automaticamente (System, LINQ, etc.)
```

### `.csproj` com implicit usings

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>  <!-- usings automáticos! -->
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

Com `ImplicitUsings`, você não precisa escrever:
- `using System;`
- `using System.Collections.Generic;`
- `using System.Linq;`
- `using System.Text;`
- `using System.Threading.Tasks;`
- E alguns outros dependendo do SDK

---

## File-Scoped Namespaces (C# 10+)

Elimina um nível de indentação desnecessário:

```csharp
// Antes — namespace com chaves (todos os tipos ficam dentro)
namespace MeuJogo.Personagens
{
    class Heroi
    {
        // ...
    }

    class Inimigo
    {
        // ...
    }
}

// Agora — namespace file-scoped (vale para o arquivo inteiro)
namespace MeuJogo.Personagens;

class Heroi
{
    // ...
}

class Inimigo
{
    // ...
}
```

---

## Primary Constructors (C# 12)

Parâmetros diretamente na declaração da classe:

```csharp
// Antes
class Heroi
{
    private readonly string _nome;
    private readonly int _nivel;

    public Heroi(string nome, int nivel)
    {
        _nome  = nome;
        _nivel = nivel;
    }
}

// Com primary constructor (C# 12)
class Heroi(string nome, int nivel)
{
    // 'nome' e 'nivel' são acessíveis em todo o corpo da classe
    public string Nome  { get; } = nome;
    public int Nivel    { get; } = nivel;

    public string Descricao => $"{nome} (Lv.{nivel})";

    public void Exibir() => Console.WriteLine($"Herói: {nome}, Nível: {nivel}");
}
```

---

## `required` Members (C# 11)

Força o uso de object initializers para propriedades obrigatórias:

```csharp
class Missao
{
    public required string Titulo       { get; init; }
    public required int RecompensaXp    { get; init; }
    public string Descricao { get; init; } = "Sem descrição";
    public bool Concluida   { get; set; }  = false;
}

// Funciona — título e recompensa fornecidos
var missao = new Missao
{
    Titulo       = "Matar o Goblin Rei",
    RecompensaXp = 500
};

// Erro de compilação — faltou 'required'
// var missao2 = new Missao { Titulo = "X" }; // faltou RecompensaXp!
```

---

## `using` para recursos disposáveis

```csharp
// Antes — precisava de bloco
using (var arquivo = new StreamReader("save.txt"))
{
    string conteudo = arquivo.ReadToEnd();
} // arquivo.Dispose() chamado aqui

// Agora — using sem bloco (descarta ao final do escopo)
using var arquivo = new StreamReader("save.txt");
string conteudo = arquivo.ReadToEnd();
// arquivo.Dispose() chamado ao final do método
```

---

## Resumo das features por versão

| Feature | Versão C# |
|---------|-----------|
| Records | 9 |
| Top-level statements | 9 |
| Pattern matching avançado | 8–11 |
| Global usings | 10 |
| File-scoped namespaces | 10 |
| Record structs | 10 |
| `required` members | 11 |
| Raw string literals `"""` | 11 |
| Primary constructors em classes | 12 |
| Collection expressions `[1, 2, 3]` | 12 |

---

## 🧪 Exercícios

1. Converta um arquivo existente para usar file-scoped namespace e primary constructors
2. Crie `GlobalUsings.cs` com os usings comuns do projeto e remova-os dos outros arquivos
3. Use `required` para garantir que `Heroi.Nome` e `Heroi.Classe` sempre sejam fornecidos no object initializer
4. **Desafio**: Refatore um sistema completo (herói + inventário + missões) para usar todas as features modernas: records, primary constructors, required, file-scoped namespaces, global usings
