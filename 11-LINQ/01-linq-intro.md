# 🔍 LINQ — Consultando Dados como um Mago

## O que é LINQ?

**Language Integrated Query** — permite consultar e transformar coleções com uma sintaxe poderosa e declarativa, direto no C#.

```csharp
// Sem LINQ — imperativo
List<Heroi> heroisFortes = new();
foreach (var h in herois)
    if (h.Nivel >= 10)
        heroisFortes.Add(h);

// Com LINQ — declarativo
var heroisFortes = herois.Where(h => h.Nivel >= 10).ToList();
```

---

## Setup — tipos de exemplo

```csharp
record Heroi(string Nome, string Classe, int Nivel, int Hp, int Xp);
record Item(string Nome, string Raridade, int Valor);
record Missao(string Titulo, bool Concluida, int Recompensa, string Classe);

var herois = new List<Heroi>
{
    new("Arthas",   "Guerreiro", 15, 100, 4500),
    new("Jaina",    "Maga",      12,  80, 3200),
    new("Thrall",   "Xamã",      18, 120, 6000),
    new("Sylvanas", "Arqueira",   9,  70, 1800),
    new("Garrosh",  "Guerreiro", 20, 150, 8000),
};

var inventario = new List<Item>
{
    new("Espada Flamejante",    "Épico",   1200),
    new("Poção de HP",          "Comum",     50),
    new("Manto do Necromante",  "Raro",     450),
    new("Bota de Couro",        "Comum",     80),
    new("Cajado Arcano",        "Épico",   1500),
    new("Anel de Sabedoria",    "Incomum",  200),
};
```

---

## Operações essenciais

### `Where` — filtragem

```csharp
// Heróis de nível >= 10
var veteranos = herois.Where(h => h.Nivel >= 10);

// Itens épicos e raros
var itensValiosos = inventario.Where(i => i.Raridade is "Épico" or "Raro");

// Guerreiros com mais de 5000 XP
var guerreirosXp = herois.Where(h => h.Classe == "Guerreiro" && h.Xp > 5000);
```

---

### `Select` — transformação (projeção)

```csharp
// Extrai só os nomes
var nomes = herois.Select(h => h.Nome);
// ["Arthas", "Jaina", "Thrall", ...]

// Cria objetos anonimos resumidos
var resumos = herois.Select(h => new { h.Nome, h.Nivel, Estrelas = h.Nivel / 5 });

// Transforma em string formatada
var fichas = herois.Select(h => $"{h.Nome} (Lv.{h.Nivel} {h.Classe})");
```

---

### `OrderBy` / `OrderByDescending`

```csharp
// Ordena por nível crescente
var porNivel = herois.OrderBy(h => h.Nivel);

// Nível decrescente, depois nome
var ranqueados = herois
    .OrderByDescending(h => h.Nivel)
    .ThenBy(h => h.Nome);

// Itens mais valiosos primeiro
var itensPorValor = inventario.OrderByDescending(i => i.Valor);
```

---

### Agregações

```csharp
// Contagem
int totalHerois   = herois.Count();
int guerreiros    = herois.Count(h => h.Classe == "Guerreiro");

// Máximo e mínimo
int nivelMax      = herois.Max(h => h.Nivel);
Heroi? heroisMaisForte = herois.MaxBy(h => h.Nivel);

// Soma e média
long xpTotal      = herois.Sum(h => (long)h.Xp);
double nivelMedio = herois.Average(h => h.Nivel);

// Valor total do inventário
int valorTotal    = inventario.Sum(i => i.Valor);
```

---

### Busca e verificação

```csharp
// Encontrar um elemento
Heroi? arthas   = herois.FirstOrDefault(h => h.Nome == "Arthas");
Heroi? mago     = herois.FirstOrDefault(h => h.Classe == "Maga");
Heroi? ultimo   = herois.LastOrDefault();

// Verificações booleanas
bool temMago     = herois.Any(h => h.Classe == "Maga");
bool todosFortees = herois.All(h => h.Nivel >= 5);
bool algumHp0   = herois.Any(h => h.Hp <= 0);

// Single — espera exatamente um resultado (lança exceção se 0 ou 2+)
Heroi jaina      = herois.Single(h => h.Nome == "Jaina");
```

---

### `Select` + `Where` encadeados

```csharp
// Pipeline: filtrar → transformar → ordenar → materializar
var resultado = herois
    .Where(h => h.Nivel >= 10)                        // filtra nível
    .Select(h => new { h.Nome, h.Nivel, h.Classe })   // projeta
    .OrderByDescending(h => h.Nivel)                  // ordena
    .ToList();                                         // materializa

foreach (var r in resultado)
    Console.WriteLine($"{r.Nome}: Lv.{r.Nivel} {r.Classe}");
```

---

### `GroupBy` — Agrupando resultados

```csharp
// Agrupar heróis por classe
var porClasse = herois.GroupBy(h => h.Classe);

foreach (var grupo in porClasse)
{
    Console.WriteLine($"\n{grupo.Key} ({grupo.Count()} heróis):");
    foreach (var h in grupo.OrderByDescending(h => h.Nivel))
        Console.WriteLine($"  • {h.Nome} Lv.{h.Nivel}");
}

// Ranking de XP por classe
var xpPorClasse = herois
    .GroupBy(h => h.Classe)
    .Select(g => new
    {
        Classe  = g.Key,
        Total   = g.Sum(h => h.Xp),
        Membros = g.Count(),
        Media   = g.Average(h => h.Xp)
    })
    .OrderByDescending(g => g.Total);
```

---

### Sintaxe de query (opcional)

```csharp
// Method syntax (recomendada para a maioria dos casos)
var r1 = herois.Where(h => h.Nivel > 10).Select(h => h.Nome);

// Query syntax (parecida com SQL — boa para joins e agrupamentos)
var r2 = from h in herois
         where h.Nivel > 10
         orderby h.Nivel descending
         select h.Nome;
```

---

## 🧪 Exercícios

1. Filtre os itens com valor > 500 e exiba-os formatados com raridade e preço
2. Calcule: total de XP de todos os heróis, média de HP, herói com maior nível
3. Agrupe o inventário por raridade e mostre contagem e valor total de cada grupo
4. **Desafio**: Crie um "Rank dos Heróis" combinando: nível × 100 + xp / 100, mostre top 3 formatado
