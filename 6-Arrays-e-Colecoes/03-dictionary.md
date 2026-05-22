# 📖 Dictionary<K, V> — O Grimório do Programador

## O que é um Dictionary?

Um Dictionary é uma coleção de **pares chave→valor**. É como um grimório onde cada feitiço tem um nome (chave) e uma descrição (valor). A busca é O(1) — instantânea, independente do tamanho!

```csharp
// Dictionary<TipoChave, TipoValor>
Dictionary<string, int> statsHeroi = new();
Dictionary<string, string> descricaoFeiticos = new();
Dictionary<int, string> nomesPorId = new();
```

---

## Criando e populando

```csharp
// Inicialização com valores
Dictionary<string, int> stats = new()
{
    { "Força",      15 },
    { "Defesa",     10 },
    { "Agilidade",  12 },
    { "Magia",       5 },
    { "Sorte",       8 }
};

// Forma alternativa (object initializer)
var stats2 = new Dictionary<string, int>
{
    ["Força"]     = 15,
    ["Defesa"]    = 10,
    ["Agilidade"] = 12
};
```

---

## Acesso e modificação

```csharp
// Ler um valor (lança KeyNotFoundException se a chave não existir!)
int forca = stats["Força"]; // 15

// Ler com segurança — TryGetValue
if (stats.TryGetValue("Magia", out int magia))
    Console.WriteLine($"Magia: {magia}");
else
    Console.WriteLine("Stat 'Magia' não encontrado.");

// Adicionar ou atualizar
stats["Luck"] = 10;    // adiciona "Luck": 10
stats["Força"] = 20;   // atualiza Força de 15 para 20

// Adicionar com verificação de duplicata
stats.TryAdd("Força", 99); // não faz nada pois "Força" já existe

// Remover
stats.Remove("Sorte");
```

---

## Verificando existência

```csharp
bool temForca = stats.ContainsKey("Força");    // verifica chave
bool temValor15 = stats.ContainsValue(15);     // verifica valor
Console.WriteLine(stats.Count);                // número de entradas
```

---

## Iterando sobre um Dictionary

```csharp
// Iterar sobre pares chave/valor
foreach (KeyValuePair<string, int> par in stats)
{
    Console.WriteLine($"{par.Key,-12}: {par.Value}");
}

// Forma moderna com desestruturação
foreach (var (nome, valor) in stats)
{
    Console.WriteLine($"{nome,-12}: {valor}");
}

// Iterar apenas sobre chaves ou valores
foreach (string nomeDoStat in stats.Keys)
    Console.Write(nomeDoStat + " | ");

foreach (int valorDoStat in stats.Values)
    Console.Write(valorDoStat + " ");
```

---

## Casos de uso em jogos

### Tabela de resistências elementais

```csharp
var resistencias = new Dictionary<string, double>
{
    ["Fogo"]      = -0.5,  // -50%: fraco a fogo
    ["Gelo"]      =  0.5,  // +50%: resistente ao gelo
    ["Raio"]      =  0.0,  // neutro
    ["Veneno"]    =  1.0,  // imune ao veneno
    ["Sagrado"]   = -1.0,  // anulado (mortos-vivos)
};

string elemento = "Fogo";
if (resistencias.TryGetValue(elemento, out double mod))
{
    int danoBase = 100;
    int danoFinal = (int)(danoBase * (1 - mod));
    Console.WriteLine($"Dano {elemento}: {danoFinal} (mod: {mod:+0%;-0%;+0%})");
}
```

### Cache de fichas de personagens

```csharp
var fichas = new Dictionary<int, string>();

void SalvarFicha(int id, string dados) => fichas[id] = dados;

string CarregarFicha(int id) =>
    fichas.TryGetValue(id, out string? dados) ? dados : "Ficha não encontrada";

SalvarFicha(1001, "Arthas|Guerreiro|15|100");
SalvarFicha(1002, "Jaina|Maga|12|60");
Console.WriteLine(CarregarFicha(1001));
```

### Contando drops

```csharp
var drops = new List<string> { "Gema", "Poção", "Gema", "Ouro", "Poção", "Gema" };
var contagem = new Dictionary<string, int>();

foreach (string drop in drops)
{
    if (contagem.ContainsKey(drop))
        contagem[drop]++;
    else
        contagem[drop] = 1;

    // Versão mais elegante:
    // contagem[drop] = contagem.GetValueOrDefault(drop, 0) + 1;
}

foreach (var (item, qtd) in contagem)
    Console.WriteLine($"{item}: {qtd}x");
```

---

## Dicionários aninhados

```csharp
// Stats por classe de personagem
var statsPorClasse = new Dictionary<string, Dictionary<string, int>>
{
    ["Guerreiro"] = new() { ["HP"] = 150, ["Forca"] = 20, ["Magia"] = 3 },
    ["Mago"]      = new() { ["HP"] = 80,  ["Forca"] = 5,  ["Magia"] = 25 },
    ["Arqueiro"]  = new() { ["HP"] = 100, ["Forca"] = 12, ["Magia"] = 8 },
};

string classe = "Mago";
Console.WriteLine($"Stats do {classe}:");
foreach (var (stat, val) in statsPorClasse[classe])
    Console.WriteLine($"  {stat}: {val}");
```

---

## 🧪 Exercícios

1. Crie um dicionário de feitiços `(nome → custo de mana)` com pelo menos 6 entradas
2. Implemente uma "tabela de fraquezas" onde dado um monstro, você encontra qual elemento causa dano dobrado
3. Crie um sistema de "pontuação de jogadores" usando `Dictionary<string, int>` que atualiza o score ao final de cada rodada
4. **Desafio**: Implemente um "sistema de idiomas" — um `Dictionary<string, Dictionary<string, string>>` onde você busca uma palavra em PT e recebe em EN, ES, JP
