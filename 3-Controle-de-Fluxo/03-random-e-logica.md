# 🎲 Números Aleatórios e Lógica de Probabilidade

## A classe `Random` — O dado do programador

Em jogos, aleatoriedade é tudo: críticos, drops de itens, chance de fuga. O C# tem a classe `Random` para isso.

```csharp
Random rng = new Random();

int dado6   = rng.Next(1, 7);    // 1 a 6 (Next é exclusivo no limite superior)
int dado20  = rng.Next(1, 21);   // 1 a 20 (D20 clássico de RPG!)
double prob = rng.NextDouble();  // 0.0 a 1.0 (para porcentagens)
```

> ⚠️ `rng.Next(1, 7)` gera de 1 a **6**, não de 1 a 7! O limite superior é **exclusivo**.

---

## Random estático (C# 6+)

Sem precisar criar instância:

```csharp
// Random.Shared é thread-safe e sempre disponível
int critico = Random.Shared.Next(1, 101); // 1 a 100
```

---

## Aplicações práticas em jogos

### Taxa de crítico

```csharp
int taxaCritico = 25; // 25% de chance
bool ehCritico = Random.Shared.Next(1, 101) <= taxaCritico;

int danoBase = 50;
int danoFinal = ehCritico ? danoBase * 2 : danoBase;

Console.WriteLine(ehCritico
    ? $"💥 CRÍTICO! {danoFinal} de dano!"
    : $"⚔️  {danoFinal} de dano.");
```

### Drop de item

```csharp
int roll = Random.Shared.Next(1, 101); // 1 a 100

string drop = roll switch
{
    <= 50  => "Nada",           // 50% de chance
    <= 75  => "Poção de HP",    // 25% de chance
    <= 90  => "Gema Mágica",    // 15% de chance
    <= 98  => "Espada Rara",    // 8% de chance
    _      => "🌟 Item Lendário!" // 2% de chance
};

Console.WriteLine($"Drop: {drop}");
```

### Variação de dano (dano mínimo/máximo)

```csharp
int danoMin = 20;
int danoMax = 35;
int dano = Random.Shared.Next(danoMin, danoMax + 1); // inclusivo no max

Console.WriteLine($"Você causou {dano} de dano! ({danoMin}-{danoMax})");
```

---

## Ternário avançado vs if/else

Este arquivo complementa o Módulo 3 mostrando como ternário e lógica booleana se combinam com aleatoriedade:

```csharp
// Fuga de batalha — ternário com lógica de negócio
int velocidadeHeroi  = 15;
int velocidadeInimigo = 12;

bool conseguiuFugir = velocidadeHeroi > velocidadeInimigo
    ? Random.Shared.Next(1, 101) <= 75   // 75% de chance se mais rápido
    : Random.Shared.Next(1, 101) <= 30;  // 30% de chance se mais lento

Console.WriteLine(conseguiuFugir ? "💨 Fugiu!" : "❌ Fuga falhou!");
```

---

## Embaralhar — Algoritmo Fisher-Yates

Para embaralhar listas de itens (inventário, cartas, etc.):

```csharp
string[] itens = { "Espada", "Escudo", "Poção", "Mapa", "Chave" };
Random rng = new Random();

// Embaralha no lugar
for (int i = itens.Length - 1; i > 0; i--)
{
    int j = rng.Next(0, i + 1);
    (itens[i], itens[j]) = (itens[j], itens[i]); // swap com tuple
}

Console.WriteLine("Itens embaralhados: " + string.Join(", ", itens));
```

---

## Semente (Seed) — Reproduzindo o mesmo "aleatório"

Útil para gerar dungeons procedurais reproduzíveis:

```csharp
// Com a mesma seed, a sequência de números é sempre igual
int seed = 42;
Random rng1 = new Random(seed);
Random rng2 = new Random(seed);

Console.WriteLine(rng1.Next(1, 100)); // sempre o mesmo número
Console.WriteLine(rng2.Next(1, 100)); // mesmo número que rng1!

// Seed baseada em input do jogador (gera dungeon única por nome)
int seedDaDungeon = "Arthas".GetHashCode();
Random dungeonRng = new Random(Math.Abs(seedDaDungeon));
```

---

## 🧪 Exercícios

1. Simule 1000 jogadas de um D20 e mostre quantas vezes saiu cada número
2. Crie um sistema de "loot table" com 5 itens de diferentes raridades
3. Implemente um sistema de combate onde o dano varia em ±20% aleatoriamente
4. **Desafio**: Gere um "mapa" aleatório de 5x5 onde cada célula é `.` (vazio), `M` (monstro) ou `T` (tesouro)
