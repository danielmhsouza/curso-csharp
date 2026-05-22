# 🔧 Extension Methods — Extendendo Tipos sem Herança

## O que são Extension Methods?

Permitem adicionar métodos a tipos existentes **sem modificá-los** — inclusive tipos do .NET como `string`, `int`, `List<T>`.

```csharp
// Classe estática — obrigatório!
static class IntExtensions
{
    // 'this int valor' — o tipo que está sendo extendido
    public static bool EhPar(this int valor) => valor % 2 == 0;
    public static int Dobrar(this int valor) => valor * 2;
    public static int Clamp(this int valor, int min, int max) => Math.Clamp(valor, min, max);
}

// Uso — parece um método nativo do int!
int nivel = 15;
Console.WriteLine(nivel.EhPar());          // false
Console.WriteLine(nivel.Dobrar());         // 30
Console.WriteLine(nivel.Clamp(1, 10));     // 10
```

---

## Extension Methods para o jogo

```csharp
static class HeroiExtensions
{
    // Calcula barra de HP visual
    public static string GetBarraHp(this Heroi heroi, int largura = 20)
    {
        double pct = (double)heroi.Hp / heroi.HpMaximo;
        int cheio  = (int)(largura * pct);
        int vazio  = largura - cheio;
        return $"[{new string('█', cheio)}{new string('░', vazio)}] {heroi.Hp}/{heroi.HpMaximo}";
    }

    // Verifica se pode atacar
    public static bool PodeAtacar(this Heroi heroi) => heroi.Hp > 0 && !heroi.Atordoado;

    // Gera ficha de personagem formatada
    public static string GetFicha(this Heroi heroi)
    {
        var sb = new System.Text.StringBuilder();
        sb.AppendLine($"┌─ {heroi.Nome.ToUpper()} ─────────────");
        sb.AppendLine($"│ Classe: {heroi.Classe} | Nível: {heroi.Nivel}");
        sb.AppendLine($"│ HP: {heroi.GetBarraHp()}");
        sb.AppendLine($"└────────────────────────────");
        return sb.ToString();
    }
}

static class StringExtensions
{
    // Trunca string longa com "..."
    public static string Truncar(this string texto, int maxLength)
        => texto.Length <= maxLength ? texto : texto[..maxLength] + "...";

    // Centraliza texto em um campo fixo
    public static string Centralizar(this string texto, int largura)
    {
        int espacos = Math.Max(0, largura - texto.Length);
        int esqe = espacos / 2;
        return texto.PadLeft(texto.Length + esqe).PadRight(largura);
    }

    // Valida nome de personagem
    public static bool EhNomeValido(this string nome)
        => nome.Length >= 3 && nome.Length <= 20 && nome.All(c => char.IsLetter(c) || c == ' ');
}

static class ListExtensions
{
    // Elemento aleatório
    public static T Aleatorio<T>(this IList<T> lista)
    {
        if (lista.Count == 0) throw new InvalidOperationException("Lista vazia");
        return lista[Random.Shared.Next(lista.Count)];
    }

    // Rotaciona a lista (move o primeiro para o fim)
    public static void Rotacionar<T>(this List<T> lista)
    {
        if (lista.Count > 1)
        {
            var primeiro = lista[0];
            lista.RemoveAt(0);
            lista.Add(primeiro);
        }
    }

    // Adiciona vários de uma vez
    public static void AdicionarVarios<T>(this List<T> lista, params T[] itens)
        => lista.AddRange(itens);
}
```

---

## Uso dos extensions

```csharp
var arthas = new Heroi("Arthas", "Guerreiro", nivel: 15, hp: 75, hpMaximo: 100);

// Uso como métodos nativos
Console.WriteLine(arthas.GetBarraHp());
Console.WriteLine(arthas.GetFicha());

string titulo = "Dungeon do Dragão";
Console.WriteLine(titulo.Truncar(10));       // "Dungeon do..."
Console.WriteLine(titulo.Centralizar(30));   // "    Dungeon do Dragão     "

string nomeJogador = "Arthas";
Console.WriteLine(nomeJogador.EhNomeValido()); // true

var inimigos = new List<string> { "Goblin", "Orc", "Troll" };
Console.WriteLine(inimigos.Aleatorio());
inimigos.Rotacionar(); // ["Orc", "Troll", "Goblin"]
```

---

## Extension Methods com LINQ

O LINQ inteiro é baseado em extension methods sobre `IEnumerable<T>`!

```csharp
// Você pode criar seus próprios "operadores LINQ"
static class EnumerableExtensions
{
    // Pega N elementos aleatórios
    public static IEnumerable<T> AmostraAleatoria<T>(this IEnumerable<T> fonte, int n)
        => fonte.OrderBy(_ => Random.Shared.Next()).Take(n);

    // Dividir em grupos de N
    public static IEnumerable<List<T>> EmGrupos<T>(this IEnumerable<T> fonte, int tamanho)
    {
        var grupo = new List<T>();
        foreach (var item in fonte)
        {
            grupo.Add(item);
            if (grupo.Count == tamanho)
            {
                yield return grupo;
                grupo = new List<T>();
            }
        }
        if (grupo.Count > 0) yield return grupo;
    }
}

// Uso
var herois = new List<string> { "Arthas", "Jaina", "Thrall", "Sylvanas", "Garrosh" };

var time = herois.AmostraAleatoria(3);  // 3 aleatórios
var duplas = herois.EmGrupos(2);        // [["Arthas","Jaina"], ["Thrall","Sylvanas"], ["Garrosh"]]
```

---

## 🧪 Exercícios

1. Crie `int.ToRomano()` que converte um nível (1–20) para algarismos romanos
2. Implemente `Heroi.EstaEmPerigo()` que retorna true se HP < 25% do máximo
3. Crie `List<Item>.ValorTotal()` e `List<Item>.FiltrarPorRaridade(string raridade)` como extensions
4. **Desafio**: Crie um conjunto de extensions para `StringBuilder` que adicione métodos como `.AppendTabela(string[][] dados)` e `.AppendTitulo(string titulo)` para gerar relatórios de batalha formatados
