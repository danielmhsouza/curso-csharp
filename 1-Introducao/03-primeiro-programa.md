# 🏰 Seu Primeiro Programa — Hello, Dungeon!

## O Clássico Hello World, com Estilo

Abra o `Program.cs` e você encontrará:

```csharp
// Mínimo possível em C# moderno (top-level statements, C# 9+)
Console.WriteLine("Hello, World!");
```

Vamos transformar isso em uma tela de abertura épica:

```csharp
Console.Clear();
Console.ForegroundColor = ConsoleColor.Cyan;
Console.WriteLine("╔══════════════════════════════╗");
Console.WriteLine("║   BEM-VINDO AO DUNGEON RPG   ║");
Console.WriteLine("╚══════════════════════════════╝");
Console.ResetColor();

Console.Write("\nDigite o nome do seu herói: ");
string nome = Console.ReadLine()!;

Console.ForegroundColor = ConsoleColor.Yellow;
Console.WriteLine($"\n⚔️  Que sua jornada comece, {nome}!");
Console.ResetColor();

Console.WriteLine("\nPressione qualquer tecla para entrar no dungeon...");
Console.ReadKey();
```

---

## A classe `Console` — Seu HUD

```csharp
Console.WriteLine("texto");    // Escreve e pula uma linha
Console.Write("texto");        // Escreve SEM pular linha
Console.ReadLine();            // Lê texto digitado pelo usuário (retorna string?)
Console.ReadKey();             // Lê um único pressionamento de tecla
Console.Clear();               // Limpa a tela
Console.Beep();                // Emite um bip (clássico dos RPGs antigos!)
```

### Lendo input do jogador

```csharp
Console.Write("Nome do herói: ");
string nomeHeroi = Console.ReadLine()!;
// O ! no final significa: "confio que o usuário digitou algo (não é nulo)"

Console.Write("Nível inicial (1-10): ");
string entrada = Console.ReadLine()!;
int nivel = int.Parse(entrada); // Converte string → int
```

---

## Cores no Console — Personalize seu HUD!

```csharp
// Mudar a cor do texto
Console.ForegroundColor = ConsoleColor.Red;
Console.WriteLine("❤️  HP: 45/100  ← CRÍTICO!");

Console.ForegroundColor = ConsoleColor.Green;
Console.WriteLine("❤️  HP: 100/100 ← CHEIO");

Console.ForegroundColor = ConsoleColor.Yellow;
Console.WriteLine("⚡ MANA: 60/80");

Console.ForegroundColor = ConsoleColor.Cyan;
Console.WriteLine("🛡️  Armadura: 25");

// SEMPRE resete ao final para não "contaminar" o próximo output
Console.ResetColor();
```

### Cores disponíveis (`ConsoleColor`)

```
Black, DarkBlue, DarkGreen, DarkCyan, DarkRed, DarkMagenta,
DarkYellow, Gray, DarkGray, Blue, Green, Cyan, Red, Magenta,
Yellow, White
```

---

## Top-Level Statements vs Forma Clássica

### Forma moderna (C# 9+ — o que usamos neste curso)

```csharp
// Program.cs — sem classe, sem Main, sem namespace explícito
Console.WriteLine("Dungeon RPG iniciado!");
```

### Forma clássica (ainda válida e usada em projetos legados)

```csharp
namespace DungeonGame;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Dungeon RPG iniciado!");
    }
}
```

> 💡 Com top-level statements, o compilador gera o `Main` automaticamente nos bastidores. As duas formas produzem o mesmo resultado!

---

## Programa completo: Tela de criação de personagem

```csharp
Console.Clear();

// Título
Console.ForegroundColor = ConsoleColor.Magenta;
Console.WriteLine("══════════════════════════════");
Console.WriteLine("   ⚔️  DUNGEON RPG — v1.0  ⚔️  ");
Console.WriteLine("══════════════════════════════");
Console.ResetColor();

// Coleta de dados
Console.Write("\nNome do herói: ");
string nome = Console.ReadLine()!;

Console.WriteLine("\nEscolha sua classe:");
Console.WriteLine("  1. ⚔️  Guerreiro");
Console.WriteLine("  2. 🔥 Mago");
Console.WriteLine("  3. 🏹 Arqueiro");
Console.Write("\nOpção: ");
string opcao = Console.ReadLine()!;

string classe = opcao switch
{
    "1" => "Guerreiro",
    "2" => "Mago",
    "3" => "Arqueiro",
    _   => "Aventureiro" // default
};

// Resultado
Console.Clear();
Console.ForegroundColor = ConsoleColor.Yellow;
Console.WriteLine($"\n✨ Personagem criado com sucesso!");
Console.ResetColor();
Console.WriteLine($"Nome:  {nome}");
Console.WriteLine($"Classe: {classe}");
Console.WriteLine($"HP:    100/100");
Console.WriteLine($"Level: 1");

Console.WriteLine("\nPressione qualquer tecla para iniciar...");
Console.ReadKey();
```

---

## 🧪 Exercícios

1. **Fácil**: Modifique o programa para exibir uma mensagem diferente conforme a classe escolhida
2. **Médio**: Adicione uma quarta classe com stats diferentes (ex: Paladino com +50 HP)
3. **Difícil**: Após criar o personagem, exiba um "card" formatado com bordas usando `─`, `│`, `╔`, `╗`, `╚`, `╝`

### Exemplo do card:
```
╔══════════════════════╗
║ 👤 Arthas            ║
║ Classe: Guerreiro    ║
║ ❤️  HP: 150/150       ║
║ ⭐ Nível: 1          ║
╚══════════════════════╝
```
