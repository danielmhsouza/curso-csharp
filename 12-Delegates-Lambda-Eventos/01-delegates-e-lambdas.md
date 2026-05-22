# 🎯 Delegates e Lambdas — Passando Funções como Parâmetros

## O que são Delegates?

Um delegate é um **tipo que representa um método** — você pode guardar um método em uma variável e chamá-lo depois.

É como criar uma "habilidade intercambiável": Arthas pode usar Golpe de Espada ou Investida — a batalha não precisa saber qual, só precisa chamar a habilidade.

---

## Delegates embutidos: `Func`, `Action`, `Predicate`

Na prática, você raramente cria delegates próprios — usa os que já existem:

```csharp
// Action — método que não retorna nada (void)
// Action<T1>, Action<T1, T2>, ...
Action<string> exibirMensagem = msg => Console.WriteLine($"🎮 {msg}");
Action<string, int> exibirDano = (nome, dano) => Console.WriteLine($"{nome} recebeu {dano} de dano");

exibirMensagem("Bem-vindo ao Dungeon!");
exibirDano("Goblin", 35);

// Func — método que retorna valor
// Func<Retorno>, Func<T1, Retorno>, Func<T1, T2, Retorno>...
Func<int, int, int> calcularDano    = (forca, nivel) => forca + nivel * 2;
Func<string, bool> nomeValido       = nome => nome.Length >= 3 && !nome.Contains(" ");
Func<int> gerarId                   = () => Random.Shared.Next(1000, 9999);

int dano = calcularDano(20, 5);   // 30
bool valido = nomeValido("Arthas"); // true

// Predicate<T> — equivale a Func<T, bool>
Predicate<string> ehArma = item => item.Contains("Espada") || item.Contains("Arco");
Console.WriteLine(ehArma("Espada Flamejante")); // true
```

---

## Lambdas — Sintaxe

```csharp
// Expressão lambda simples
Func<int, int> dobrar = x => x * 2;

// Lambda com múltiplos parâmetros
Func<int, int, int> soma = (a, b) => a + b;

// Lambda com corpo de bloco
Func<int, string> descreverNivel = nivel =>
{
    if (nivel < 5)  return "Novato";
    if (nivel < 15) return "Veterano";
    if (nivel < 25) return "Mestre";
    return "Lendário";
};

// Lambda sem parâmetros
Action saudar = () => Console.WriteLine("Olá, aventureiro!");
```

---

## Delegates como parâmetros de método

```csharp
class SistemaDeHabilidades
{
    public string Nome { get; }
    public int Hp      { get; private set; }

    public SistemaDeHabilidades(string nome, int hp) { Nome = nome; Hp = hp; }

    // Aceita qualquer "estratégia de ataque"
    public void Atacar(SistemaDeHabilidades alvo, Func<int> calcularDano, Action<string>? aoAcertar = null)
    {
        int dano = calcularDano();
        alvo.Hp -= dano;
        Console.WriteLine($"{Nome} atacou {alvo.Nome}: {dano} de dano!");
        aoAcertar?.Invoke(alvo.Nome);
    }
}

var arthas = new SistemaDeHabilidades("Arthas", 100);
var goblin = new SistemaDeHabilidades("Goblin", 40);

// Passando diferentes estratégias
arthas.Atacar(goblin,
    calcularDano: () => Random.Shared.Next(10, 25),           // ataque normal
    aoAcertar: alvo => Console.WriteLine($"  {alvo} recuou!"));

arthas.Atacar(goblin,
    calcularDano: () => Random.Shared.Next(20, 50) * 2,       // crítico!
    aoAcertar: alvo => Console.WriteLine($"  💥 CRÍTICO em {alvo}!"));
```

---

## Closures — Capturando variáveis externas

```csharp
// Lambda captura variáveis do escopo externo
int bonusDano = 10;
Func<int, int> ataqueComBonus = dano => dano + bonusDano;

Console.WriteLine(ataqueComBonus(20)); // 30

bonusDano = 25; // altera a variável capturada
Console.WriteLine(ataqueComBonus(20)); // 45 — usa o valor atual!

// Uso prático: fábrica de funções
static Func<int> CriarContador(int inicio = 0)
{
    int contador = inicio; // capturada pela closure
    return () => ++contador;
}

var turno = CriarContador(1);
Console.WriteLine(turno()); // 1
Console.WriteLine(turno()); // 2
Console.WriteLine(turno()); // 3
```

---

## Delegates multicast — Encadeando múltiplos métodos

```csharp
// Delegates podem apontar para múltiplos métodos!
Action<string> log = msg => Console.WriteLine($"[LOG] {msg}");
log += msg => Console.WriteLine($"[AUDIT] {msg}");
log += msg => Console.WriteLine($"[SAVE] Gravando: {msg}");

log("Goblin derrotado!"); // chama os 3 métodos em sequência

// Remover um método do delegate
Action<string> exibir = Console.WriteLine;
log -= exibir; // remove se existir
```

---

## Eventos — `event` keyword

```csharp
class Heroi
{
    public string Nome { get; }
    public int Hp      { get; private set; }
    public int HpMaximo { get; }

    // Declaração do evento
    public event Action<int>?   AoReceberDano;   // recebe a quantidade de dano
    public event Action?        AoMorrer;
    public event Action<int>?   AoSubirNivel;

    public Heroi(string nome, int hp)
    {
        Nome    = nome;
        HpMaximo = hp;
        Hp      = hp;
    }

    public void ReceberDano(int dano)
    {
        Hp = Math.Max(0, Hp - dano);
        AoReceberDano?.Invoke(dano); // dispara o evento

        if (Hp == 0)
            AoMorrer?.Invoke();
    }
}

// Assinando o evento
var arthas = new Heroi("Arthas", 100);

arthas.AoReceberDano += dano =>
    Console.WriteLine($"💢 Arthas tomou {dano} de dano! HP: {arthas.Hp}");

arthas.AoMorrer += () =>
    Console.WriteLine("☠️  Arthas caiu em batalha!");

arthas.ReceberDano(35); // dispara AoReceberDano
arthas.ReceberDano(80); // dispara AoReceberDano e AoMorrer
```

---

## EventHandler — padrão padrão do .NET

```csharp
class BatalhaEventArgs : EventArgs
{
    public string Atacante   { get; init; } = "";
    public string Alvo       { get; init; } = "";
    public int Dano          { get; init; }
    public bool FoiCritico   { get; init; }
}

class SistemaDeBatalha
{
    // EventHandler<T> é um delegate padrão: (sender, args) => void
    public event EventHandler<BatalhaEventArgs>? AoAtacar;

    public void RealizarAtaque(string atacante, string alvo, int dano)
    {
        bool critico = dano > 40;
        AoAtacar?.Invoke(this, new BatalhaEventArgs
        {
            Atacante = atacante,
            Alvo     = alvo,
            Dano     = dano,
            FoiCritico = critico
        });
    }
}

var sistema = new SistemaDeBatalha();
sistema.AoAtacar += (sender, e) =>
{
    string emoji = e.FoiCritico ? "💥 CRÍTICO!" : "⚔️ ";
    Console.WriteLine($"{emoji} {e.Atacante} → {e.Alvo}: {e.Dano} de dano");
};
```

---

## 🧪 Exercícios

1. Crie um `Func<Heroi, int>` que calcula o "poder total" de um herói (nível × 10 + hp / 2)
2. Implemente `ProcessarInventario(List<Item> itens, Func<Item, bool> filtro, Action<Item> acao)` — filtra e aplica uma ação em cada item filtrado
3. Crie um sistema de eventos para `DungeonExplorada`: dispara quando herói entra, encontra tesouro, e sai
4. **Desafio**: Implemente um "sistema de efeitos" onde cada habilidade é um `Func<Heroi, Heroi, ResultadoAtaque>` — crie 5 habilidades diferentes e um combate que as usa alternadamente
