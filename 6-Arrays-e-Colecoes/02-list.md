# 📋 List<T> — O Inventário Dinâmico

## Por que usar List ao invés de Array?

Arrays têm tamanho fixo. Na vida real de um jogo, você não sabe de antemão quantos itens o jogador vai coletar.

```csharp
// Array: precisa definir o tamanho no início
string[] inventarioFixo = new string[20]; // e se o jogador tiver 21 itens?

// List: cresce conforme necessário
List<string> inventario = new List<string>();
// ou a forma moderna (C# 9+):
List<string> inventario2 = [];
```

---

## Operações básicas

```csharp
List<string> inventario = new();

// Adicionar
inventario.Add("Espada de Ferro");
inventario.Add("Escudo de Couro");
inventario.Add("Poção de HP");
inventario.Add("Mapa do Dungeon");

// Verificar
Console.WriteLine(inventario.Count);          // 4 (não .Length!)
Console.WriteLine(inventario.Contains("Espada de Ferro")); // true

// Acessar por índice (igual ao array)
Console.WriteLine(inventario[0]);             // "Espada de Ferro"

// Remover
inventario.Remove("Poção de HP");             // remove por valor (remove o primeiro)
inventario.RemoveAt(0);                       // remove por índice

// Limpar tudo
inventario.Clear();
```

---

## Inicialização com valores

```csharp
List<string> habilidades = new()
{
    "Golpe Poderoso",
    "Bloqueio",
    "Rajada de Flechas",
    "Grito de Guerra"
};

// Também: usando collection expression (C# 12)
List<string> habs2 = ["Golpe", "Magia", "Cura"];
```

---

## Inserir e reordenar

```csharp
List<string> fila = new() { "Goblin", "Orc", "Troll" };

fila.Insert(0, "Rata");          // insere na posição 0: ["Rata", "Goblin", "Orc", "Troll"]
fila.Insert(2, "Kobold");        // insere na posição 2

fila.Sort();                     // ordena alfabeticamente
fila.Reverse();                  // inverte a ordem
```

---

## Busca e verificação

```csharp
List<string> itens = new() { "Espada", "Escudo", "Poção", "Mapa", "Chave" };

// IndexOf — índice do item (-1 se não existir)
int idx = itens.IndexOf("Poção");      // 2
int naoExiste = itens.IndexOf("Arco"); // -1

// Find — encontra o primeiro que satisfaz condição
string? primeiroPocao = itens.Find(item => item.Contains("Poção"));

// FindAll — todos que satisfazem
List<string> pocoes = itens.FindAll(item => item.Contains("Poção"));

// Exists — tem algum que satisfaz?
bool temArma = itens.Exists(item => item == "Espada" || item == "Arco");
```

---

## List com tipos complexos

```csharp
// Usando records para representar itens
record Item(string Nome, string Tipo, int Valor, int Quantidade);

List<Item> inventario = new()
{
    new("Espada Longa",    "Arma",       200, 1),
    new("Poção de HP",     "Consumível",  30, 3),
    new("Armadura de Ferro","Armadura",  350, 1),
    new("Poção de Mana",   "Consumível",  50, 2),
    new("Chave de Ouro",   "Chave",       0, 1),
};

// Exibir apenas consumíveis
Console.WriteLine("=== Consumíveis ===");
foreach (var item in inventario.FindAll(i => i.Tipo == "Consumível"))
{
    Console.WriteLine($"  {item.Nome} x{item.Quantidade} — {item.Valor}g");
}

// Valor total do inventário
int totalGold = 0;
foreach (var item in inventario)
    totalGold += item.Valor * item.Quantidade;

Console.WriteLine($"Valor total: {totalGold}g");
```

---

## Convertendo entre Array e List

```csharp
// Array → List
string[] arr = { "Espada", "Escudo", "Poção" };
List<string> lista = new List<string>(arr);
List<string> lista2 = arr.ToList(); // com LINQ

// List → Array
string[] arr2 = lista.ToArray();
```

---

## Capacidade e performance

```csharp
// Se você sabe de antemão o tamanho aproximado, diga isso
// (evita realocações de memória internas)
List<string> ranking = new List<string>(capacity: 100);

Console.WriteLine($"Capacidade: {ranking.Capacity}"); // 100
Console.WriteLine($"Count: {ranking.Count}");         // 0

ranking.Add("Arthas");
Console.WriteLine($"Count: {ranking.Count}");         // 1
```

---

## 🧪 Exercícios

1. Crie um sistema de inventário com adicionar, remover e listar itens via menu no console
2. Implemente uma "fila de batalha": adicione monstros e processe um por um (simulando turnos)
3. Use `FindAll` para filtrar itens de um inventário por tipo (Arma, Armadura, Consumível)
4. **Desafio**: Implemente um sistema de "baú de itens" onde o jogador pode: listar, mover itens para o inventário, e ordenar por valor
