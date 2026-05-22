# 🔮 LINQ Avançado — Joins, Agregações e Performance

## `SelectMany` — Achatar coleções aninhadas

```csharp
record Heroi(string Nome, List<string> Habilidades);

var herois = new List<Heroi>
{
    new("Arthas",  new() { "Espada da Morte", "Escudo Sagrado", "Punho de Gelo" }),
    new("Jaina",   new() { "Bola de Fogo", "Teletransporte", "Invocar Tempestade" }),
    new("Thrall",  new() { "Raio", "Cura da Terra", "Fúria do Vento" }),
};

// Sem SelectMany — lista de listas
IEnumerable<List<string>> aninhado = herois.Select(h => h.Habilidades);

// Com SelectMany — lista plana de todas as habilidades
IEnumerable<string> todasHabilidades = herois.SelectMany(h => h.Habilidades);
// ["Espada da Morte", "Escudo Sagrado", "Punho de Gelo", "Bola de Fogo", ...]

// Com projeção: habilidade + quem tem ela
var habilidadesComDono = herois
    .SelectMany(h => h.Habilidades, (heroi, habilidade) => new { heroi.Nome, habilidade });
```

---

## `Join` — Unindo duas coleções

```csharp
record Heroi(int Id, string Nome);
record Missao(int HeroiId, string Titulo, int Recompensa);

var herois = new List<Heroi>
{
    new(1, "Arthas"),
    new(2, "Jaina"),
    new(3, "Thrall"),
};

var missoes = new List<Missao>
{
    new(1, "Matar o Goblin Rei",    500),
    new(1, "Explorar a Caverna",    300),
    new(2, "Criar Teleporte Arcano", 800),
    new(2, "Estudar Runas",         200),
};

// Join — combina heróis com suas missões
var heroiComMissao = herois.Join(
    missoes,
    heroi   => heroi.Id,
    missao  => missao.HeroiId,
    (heroi, missao) => new { heroi.Nome, missao.Titulo, missao.Recompensa }
);

foreach (var item in heroiComMissao)
    Console.WriteLine($"{item.Nome}: {item.Titulo} (+{item.Recompensa} ouro)");
```

---

## `GroupJoin` — Left Join (inclui sem correspondência)

```csharp
// GroupJoin — herói pode ter 0 ou N missões
var heroisComMissoes = herois.GroupJoin(
    missoes,
    heroi   => heroi.Id,
    missao  => missao.HeroiId,
    (heroi, missaoDoHeroi) => new
    {
        heroi.Nome,
        Missoes = missaoDoHeroi.ToList()
    }
);

foreach (var item in heroisComMissoes)
{
    if (item.Missoes.Count == 0)
        Console.WriteLine($"{item.Nome}: sem missões ativas");
    else
        Console.WriteLine($"{item.Nome}: {item.Missoes.Count} missões, total de {item.Missoes.Sum(m => m.Recompensa)} ouro");
}
// Thrall aparece mesmo sem missões!
```

---

## `Zip` — Unindo dois arrays em paralelo

```csharp
var nomes   = new[] { "Arthas", "Jaina", "Thrall" };
var niveis  = new[] { 15, 12, 18 };
var classes = new[] { "Guerreiro", "Maga", "Xamã" };

// Zip une elemento por índice
var fichas = nomes.Zip(niveis, (nome, nivel) => $"{nome} Lv.{nivel}");
// ["Arthas Lv.15", "Jaina Lv.12", "Thrall Lv.18"]

// Zip com 3 coleções (C# 9+)
var completo = nomes.Zip(niveis).Zip(classes)
    .Select(x => $"{x.First.First} (Lv.{x.First.Second} {x.Second})");
```

---

## `Aggregate` — Redução customizada

```csharp
var numeros = new[] { 1, 2, 3, 4, 5 };

// Equivale a: ((((1 + 2) + 3) + 4) + 5) = 15
int soma = numeros.Aggregate((acc, atual) => acc + atual);

// Com seed inicial — gera relatório de batalha
var danos = new[] { 25, 40, 15, 60, 30 };
string relatorio = danos.Aggregate(
    seed: "Danos: ",
    (acc, dano) => acc + $"{dano} "
);
// "Danos: 25 40 15 60 30 "

// Total de XP de um grupo de missões
var recompensas = new[] { 300, 500, 200, 800 };
int totalXp = recompensas.Aggregate(0, (acc, xp) => acc + xp);
```

---

## `Distinct` e `DistinctBy`

```csharp
var drops = new[] { "Poção", "Espada", "Poção", "Ouro", "Espada", "Chave" };

// Sem duplicatas
var itemsUnicos = drops.Distinct();
// ["Poção", "Espada", "Ouro", "Chave"]

// Heróis únicos por classe (pega o primeiro de cada classe)
var umPorClasse = herois.DistinctBy(h => h.Classe);
```

---

## Performance — Execução preguiçosa (lazy evaluation)

```csharp
// LINQ usa lazy evaluation — o query NÃO executa até ser materializado
var query = herois.Where(h => h.Nivel > 10); // nada executou ainda

Console.WriteLine("Antes de iterar");

foreach (var h in query) // aqui o Where é executado
    Console.WriteLine(h.Nome);

// Para executar imediatamente (e capturar o estado atual):
var lista     = herois.Where(h => h.Nivel > 10).ToList();     // List<T>
var array     = herois.Where(h => h.Nivel > 10).ToArray();    // T[]
var dicionario = herois.ToDictionary(h => h.Id, h => h.Nome); // Dictionary<K,V>
var hashSet   = herois.Select(h => h.Classe).ToHashSet();      // HashSet<T>
```

> ⚠️ **Atenção**: múltiplas iterações sobre um `IEnumerable<T>` lazy reexecutam o query cada vez. Use `.ToList()` para executar uma vez e reutilizar.

---

## Comparação: LINQ vs loop manual

| Cenário | LINQ | Loop manual |
|---------|------|-------------|
| Filtragem simples | ✅ Conciso | ✅ Equivalente |
| Transformação | ✅ Expressivo | OK |
| Agrupamento | ✅ Muito mais simples | ❌ Verboso |
| Join de coleções | ✅ Muito mais simples | ❌ Muito verboso |
| Performance crítica (hot path) | ⚠️ Overhead small | ✅ Mais rápido |
| Leitura/manutenção | ✅ Mais legível | Depende |

---

## 🧪 Exercícios

1. Dado um `List<Dungeon>` onde cada `Dungeon` tem `List<Inimigo>`, use `SelectMany` para obter todos os inimigos de todas as dungeons
2. Use `Join` para unir `Herois` e `MissoesAtivas`, calculando quanto XP cada herói vai ganhar
3. Use `GroupBy` + `Aggregate` para criar um resumo textual: "Classe X: N heróis, Y de XP total"
4. **Desafio**: Sistema de ranking: combine herói + missões completadas + itens no inventário para calcular um "poder total" e gere um ranking top 5 usando apenas LINQ
