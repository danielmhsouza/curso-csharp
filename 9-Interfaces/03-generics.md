# 🧩 Generics — Código Reutilizável para Qualquer Tipo

## O problema sem Generics

```csharp
// Sem generics: método específico para cada tipo
static int EncontrarMaximoInt(int[] valores) { /* ... */ }
static double EncontrarMaximoDouble(double[] valores) { /* ... */ }
static string EncontrarMaximoString(string[] valores) { /* ... */ }

// Com generics: um único método para qualquer tipo!
static T EncontrarMaximo<T>(T[] valores) where T : IComparable<T>
{
    T maximo = valores[0];
    foreach (T v in valores)
        if (v.CompareTo(maximo) > 0) maximo = v;
    return maximo;
}
```

---

## Sintaxe básica

```csharp
// Método genérico
static T Primeiro<T>(List<T> lista) => lista[0];

// Classe genérica
class Caixote<T>
{
    private List<T> _itens = new();

    public void Adicionar(T item) => _itens.Add(item);
    public T Retirar()
    {
        var item = _itens[^1];
        _itens.RemoveAt(_itens.Count - 1);
        return item;
    }
    public int Quantidade => _itens.Count;
}

// Uso — T é substituído pelo tipo real na chamada
var caixoteDeItens = new Caixote<string>();
caixoteDeItens.Adicionar("Espada");
caixoteDeItens.Adicionar("Poção");

var caixoteDeNumeros = new Caixote<int>();
caixoteDeNumeros.Adicionar(100);
caixoteDeNumeros.Adicionar(250);
```

---

## Constraints (restrições) — Limitando os tipos aceitos

```csharp
// where T : tipo → T deve ser ou herdar daquele tipo
static void ExibirPersonagem<T>(T entidade) where T : EntidadeDeBatalha
{
    entidade.ExibirStatus();
}

// where T : interface → T deve implementar a interface
static void CurarEntidade<T>(T entidade, int quantidade)
    where T : ICuravel
{
    entidade.Curar(quantidade);
    Console.WriteLine($"{entidade.Nome} recuperou {quantidade} HP");
}

// Múltiplas constraints
static void ProcessarEntidade<T>(T e)
    where T : EntidadeDeBatalha, IAtacante, new()
{
    // T deve: herdar de EntidadeDeBatalha, implementar IAtacante, e ter construtor vazio
}
```

### Tipos de constraints

| Constraint | Significado |
|------------|-------------|
| `where T : class` | T é um tipo referência |
| `where T : struct` | T é um tipo valor |
| `where T : new()` | T tem construtor sem parâmetros |
| `where T : BaseClass` | T herda de BaseClass |
| `where T : IInterface` | T implementa IInterface |
| `where T : notnull` | T não pode ser nullable |

---

## Exemplo prático: Repositório genérico de jogo

```csharp
// Repositório que funciona para qualquer entidade com Id
interface IEntidade
{
    int Id { get; }
    string Nome { get; }
}

class Repositorio<T> where T : IEntidade
{
    private Dictionary<int, T> _dados = new();

    public void Adicionar(T entidade)
    {
        if (_dados.ContainsKey(entidade.Id))
            throw new InvalidOperationException($"Id {entidade.Id} já existe!");
        _dados[entidade.Id] = entidade;
    }

    public T? BuscarPorId(int id)
        => _dados.TryGetValue(id, out T? entidade) ? entidade : default;

    public List<T> BuscarTodos() => new(_dados.Values);

    public void Remover(int id) => _dados.Remove(id);

    public int Total => _dados.Count;
}

// Uso do repositório genérico
record Heroi(int Id, string Nome, string Classe) : IEntidade;
record Missao(int Id, string Nome, int RecompensaXp) : IEntidade;

var herois = new Repositorio<Heroi>();
herois.Adicionar(new Heroi(1, "Arthas",  "Guerreiro"));
herois.Adicionar(new Heroi(2, "Jaina",   "Maga"));

var missoes = new Repositorio<Missao>();
missoes.Adicionar(new Missao(101, "Matar o Goblin Rei", 500));

Console.WriteLine($"Heróis: {herois.Total}, Missões: {missoes.Total}");
```

---

## Pair<T, U> — Dois tipos diferentes

```csharp
class Par<T, U>
{
    public T Primeiro { get; }
    public U Segundo  { get; }

    public Par(T primeiro, U segundo)
    {
        Primeiro = primeiro;
        Segundo  = segundo;
    }

    public override string ToString() => $"({Primeiro}, {Segundo})";
}

// Resultado de batalha: (vencedor, dano total)
var resultado = new Par<string, int>("Arthas", 234);
Console.WriteLine(resultado); // (Arthas, 234)

// Coordenada no mapa
var posicao = new Par<int, int>(5, 3);

// Na prática, use ValueTuple ou KeyValuePair para casos simples:
(string nome, int dano) r2 = ("Arthas", 234);
```

---

## Métodos de extensão genéricos

```csharp
static class ColecaoExtensions
{
    // Pega um elemento aleatório de qualquer lista
    public static T Aleatorio<T>(this IList<T> lista)
    {
        if (lista.Count == 0) throw new InvalidOperationException("Lista vazia!");
        return lista[Random.Shared.Next(lista.Count)];
    }

    // Embaralha qualquer lista
    public static void Embaralhar<T>(this IList<T> lista)
    {
        for (int i = lista.Count - 1; i > 0; i--)
        {
            int j = Random.Shared.Next(i + 1);
            (lista[i], lista[j]) = (lista[j], lista[i]);
        }
    }
}

// Uso
var inimigos = new List<string> { "Goblin", "Orc", "Troll", "Dragão" };
Console.WriteLine(inimigos.Aleatorio()); // elemento aleatório
inimigos.Embaralhar();
Console.WriteLine(string.Join(", ", inimigos)); // ordem embaralhada
```

---

## 🧪 Exercícios

1. Crie um `Pilha<T>` genérico (como Stack<T> mas do zero) com Push, Pop e Peek
2. Implemente `MinMax<T>(IEnumerable<T> itens) where T : IComparable<T>` que retorna (mínimo, máximo)
3. Crie `Inventario<T> where T : IItem` que gerencia itens com limite de capacidade
4. **Desafio**: Implemente um `EventBus<TEvento>` genérico — sistema de publicação/assinatura de eventos do jogo
