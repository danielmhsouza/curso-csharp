# 🎒 Foreach — Percorrendo Coleções com Elegância

## O que é o `foreach`?

Use `foreach` quando quiser **percorrer todos os elementos** de uma coleção (array, lista, etc.) sem se preocupar com índices.

```csharp
string[] inventario = { "Espada", "Escudo", "Poção", "Mapa", "Chave" };

// Forma com for (verbose)
for (int i = 0; i < inventario.Length; i++)
{
    Console.WriteLine(inventario[i]);
}

// Forma com foreach (clean e legível)
foreach (string item in inventario)
{
    Console.WriteLine(item);
}
```

---

## Foreach em diferentes coleções

```csharp
// Array
int[] danos = { 15, 22, 8, 45, 30 };
int totalDano = 0;
foreach (int dano in danos)
{
    totalDano += dano;
}
Console.WriteLine($"Dano total: {totalDano}");

// List<T>
var habilidades = new List<string> { "Golpe", "Bloqueio", "Carga", "Grito de Guerra" };
foreach (string hab in habilidades)
{
    Console.WriteLine($"  ⚔️  {hab}");
}

// Dictionary<K, V>
var statsHeroi = new Dictionary<string, int>
{
    { "Força",    15 },
    { "Defesa",   10 },
    { "Agilidade", 12 },
    { "Magia",     5 }
};

foreach (var (stat, valor) in statsHeroi)  // desestruturação de KeyValuePair
{
    Console.WriteLine($"{stat,-12}: {valor}");
}
```

---

## Foreach com índice (via LINQ)

Se precisar do índice junto com o valor:

```csharp
string[] missoes = { "Matar o Goblin", "Encontrar a Chave", "Salvar a Aldeia" };

foreach (var (missao, i) in missoes.Select((m, idx) => (m, idx)))
{
    Console.WriteLine($"[{i + 1}] {missao}");
}
```

Ou simplesmente use `for` quando precisar do índice.

---

## Limitações do foreach

O `foreach` é **somente leitura** — você não pode modificar a coleção enquanto itera:

```csharp
var inimigos = new List<string> { "Goblin", "Orc", "Troll" };

// ❌ ERRO em tempo de execução!
foreach (string inimigo in inimigos)
{
    if (inimigo == "Orc")
        inimigos.Remove(inimigo); // InvalidOperationException!
}

// ✅ Correto — itere sobre uma cópia ou use for reverso
foreach (string inimigo in inimigos.ToList()) // .ToList() cria cópia
{
    if (inimigo == "Orc")
        inimigos.Remove(inimigo); // OK!
}
```

---

## Exemplo completo: Sistema de inventário

```csharp
var inventario = new List<(string Nome, int Quantidade, int Preco)>
{
    ("Poção de HP",    3, 30),
    ("Poção de Mana",  1, 50),
    ("Espada Longa",   1, 150),
    ("Escudo de Ferro",1, 120),
    ("Tocha",          5, 5)
};

Console.WriteLine("╔══════════════════════════════════════╗");
Console.WriteLine("║           📦 INVENTÁRIO              ║");
Console.WriteLine("╠══════════════════════════════════════╣");

int valorTotal = 0;
foreach (var (nome, qtd, preco) in inventario)
{
    int subtotal = qtd * preco;
    valorTotal += subtotal;
    Console.WriteLine($"║ {nome,-20} x{qtd}  {subtotal,5}g ║");
}

Console.WriteLine("╠══════════════════════════════════════╣");
Console.WriteLine($"║ {"TOTAL",-27} {valorTotal,5}g ║");
Console.WriteLine("╚══════════════════════════════════════╝");
```

---

## Foreach vs For — Quando usar cada um?

| Situação | Use |
|----------|-----|
| Percorrer todos os elementos | `foreach` |
| Precisar do índice | `for` |
| Modificar a coleção enquanto itera | `for` reverso |
| Condição de parada complexa | `while` ou `for` |
| Apenas ler/processar cada elemento | `foreach` |

---

## 🧪 Exercícios

1. Dado um array de monstros com HP, use `foreach` para encontrar o mais forte
2. Crie um "loot drop": um inventário de possíveis drops com raridade, e exiba quais foram coletados
3. Use `foreach` em um `Dictionary<string, int>` de skills para exibir o nome e o custo de mana de cada uma
4. **Desafio**: Implemente um sistema de "efeitos ativos": uma lista de `(string Nome, int TurnosRestantes)`, decremente os turnos a cada rodada e remova os que chegaram a zero
