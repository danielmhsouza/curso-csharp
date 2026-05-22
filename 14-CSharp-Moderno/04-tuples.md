# 📦 Tuplas e Deconstrução — Múltiplos Valores de Uma Vez

## O problema de retornar múltiplos valores

```csharp
// Antes — precisava criar uma classe ou usar out
class ResultadoAtaque { public int Dano; public bool FoiCritico; }

static ResultadoAtaque Atacar(int forca) { /* ... */ } // verboso!

// Com tupla — simples e direto
static (int dano, bool critico) Atacar(int forca)
{
    int dano    = forca + Random.Shared.Next(1, 10);
    bool critico = Random.Shared.NextDouble() < 0.2;
    return (dano, critico);
}
```

---

## Sintaxe de tuplas

```csharp
// Criação — elementos com nome
var heroi = (nome: "Arthas", nivel: 15, hp: 100);
Console.WriteLine(heroi.nome);  // Arthas
Console.WriteLine(heroi.nivel); // 15

// Sem nomes (acesso por Item1, Item2...)
var coords = (5, 3);
Console.WriteLine(coords.Item1); // 5 — menos legível

// Tipo explícito
(string nome, int nivel, int hp) personagem = ("Jaina", 12, 80);

// ValueTuple — struct (stack, sem alocação no heap)
ValueTuple<string, int> par = ("Espada", 200);
```

---

## Retorno de múltiplos valores

```csharp
static (int dano, bool critico, string efeito) RealizarAtaque(Heroi atacante, Heroi alvo)
{
    int dano    = atacante.Forca + Random.Shared.Next(1, atacante.Nivel);
    bool critico = Random.Shared.NextDouble() < 0.15;
    if (critico) dano *= 2;

    string efeito = critico ? "💥 CRÍTICO!" : "⚔️  Normal";
    alvo.Hp -= dano;
    return (dano, critico, efeito);
}

// Uso
var (dano, critico, efeito) = RealizarAtaque(arthas, goblin);
Console.WriteLine($"{efeito} — {dano} de dano!");
```

---

## Deconstrução — `var (a, b) = ...`

```csharp
// Desestrutura a tupla em variáveis separadas
var resultado = (dano: 35, critico: true);
var (dano, critico) = resultado; // desestrutura

// Descartando valores com _
var (_, soCritico) = resultado;  // ignora o dano

// Em foreach
var ataques = new List<(string atacante, int dano)>
{
    ("Arthas", 30), ("Jaina", 45), ("Thrall", 25)
};

foreach (var (nome, dano) in ataques)
    Console.WriteLine($"{nome}: {dano} de dano");

// Desestruturando records e classes (com Deconstruct)
record Heroi(string Nome, string Classe, int Nivel)
{
    // Record gera Deconstruct automaticamente
}

var heroi = new Heroi("Arthas", "Guerreiro", 15);
var (nome, classe, nivel) = heroi; // deconstrução do record
Console.WriteLine($"{nome} é um {classe} de nível {nivel}");
```

---

## `Deconstruct` customizado

```csharp
class Coordenada
{
    public int X { get; set; }
    public int Y { get; set; }
    public string Zona { get; set; } = "";

    // Método Deconstruct — permite desestruturar a classe
    public void Deconstruct(out int x, out int y) { x = X; y = Y; }
    public void Deconstruct(out int x, out int y, out string zona) { x = X; y = Y; zona = Zona; }
}

var pos = new Coordenada { X = 5, Y = 3, Zona = "Dungeon" };
var (x, y)       = pos; // usa o primeiro Deconstruct
var (x2, y2, z)  = pos; // usa o segundo Deconstruct

Console.WriteLine($"Posição: ({x}, {y}) — {z}");
```

---

## Tuplas vs Records — quando usar cada um?

| | Tupla | Record |
|-|-------|--------|
| Nomes de propriedades | Opcionais | Sempre tem |
| Serialização | Difícil | Fácil |
| Legibilidade | Média | Alta |
| Documentação/API pública | ❌ Evite | ✅ Use |
| Retorno interno rápido | ✅ Perfeito | OK |
| Com validação | ❌ Sem construtor | ✅ Use record |

```csharp
// ✅ Tupla — retorno interno temporário
private static (int min, int max) GetRange(int[] valores) => (valores.Min(), valores.Max());

// ✅ Record — dado que vai aparecer na API pública, ser serializado, etc.
public record ResultadoBatalha(string Vencedor, int DanoTotal, int TurnosDecorridos);
```

---

## 🧪 Exercícios

1. Refatore `int Atacar(Heroi alvo)` para retornar `(int dano, bool critico, int hpRestante)`
2. Use deconstrução em um `foreach` sobre `Dictionary<string, int>` (recursos do jogo)
3. Crie `Deconstruct` para uma classe `Missao` e use-o num `var (titulo, recompensa, concluida) = missao`
4. **Desafio**: Implemente um mini-battle-report: `(string resumo, int totalDano, Heroi? vencedor) AnalisarBatalha(IEnumerable<(string atacante, int dano)> log)`
