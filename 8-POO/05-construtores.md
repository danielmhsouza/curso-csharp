# 🏗️ Construtores — Inicializando Objetos Corretamente

## O que é um construtor?

Um construtor é um método especial que executa **ao criar um objeto** com `new`. Garante que o objeto nasce em um estado válido.

```csharp
class Personagem
{
    public string Nome { get; private set; }
    public int Hp      { get; private set; }

    // Construtor: mesmo nome da classe, sem tipo de retorno
    public Personagem(string nome, int hp)
    {
        if (string.IsNullOrWhiteSpace(nome))
            throw new ArgumentException("Nome não pode ser vazio!");
        if (hp <= 0)
            throw new ArgumentOutOfRangeException(nameof(hp), "HP deve ser positivo!");

        Nome = nome;
        Hp   = hp;
    }
}

// new chama o construtor
var heroi = new Personagem("Arthas", 100);
// var invalido = new Personagem("", -50); ← lança exceção
```

---

## Múltiplos construtores (sobrecarga)

```csharp
class Item
{
    public string Nome     { get; private set; }
    public int Valor       { get; private set; }
    public string Tipo     { get; private set; }
    public int Quantidade  { get; private set; }

    // Construtor completo
    public Item(string nome, int valor, string tipo, int quantidade)
    {
        Nome       = nome;
        Valor      = valor;
        Tipo       = tipo;
        Quantidade = quantidade;
    }

    // Construtor simplificado — chama o completo com : this(...)
    public Item(string nome, int valor, string tipo)
        : this(nome, valor, tipo, 1) { }

    // Construtor mínimo
    public Item(string nome)
        : this(nome, 0, "Geral", 1) { }
}

// Diferentes formas de criar
var espada = new Item("Espada Longa", 200, "Arma", 1);
var pocao  = new Item("Poção de HP", 30, "Consumível");
var chave  = new Item("Chave Misteriosa");
```

---

## Encadeamento de construtores com `this`

```csharp
class Dungeon
{
    public string Nome    { get; private set; }
    public int NivelMin   { get; private set; }
    public int NivelMax   { get; private set; }
    public List<string> Inimigos { get; private set; }

    // Construtor principal
    public Dungeon(string nome, int nivelMin, int nivelMax, List<string> inimigos)
    {
        Nome     = nome;
        NivelMin = nivelMin;
        NivelMax = nivelMax;
        Inimigos = inimigos;
    }

    // Versões simplificadas encadeadas
    public Dungeon(string nome, int nivelMin, int nivelMax)
        : this(nome, nivelMin, nivelMax, new List<string>()) { }

    public Dungeon(string nome)
        : this(nome, 1, 10) { }
}
```

---

## Construtor estático

Executado uma única vez antes de qualquer instância ser criada:

```csharp
class ConfigJogo
{
    public static int VidaInicial   { get; private set; }
    public static int ManaInicial   { get; private set; }
    public static string Idioma     { get; private set; } = "";

    // Construtor estático — roda antes de qualquer new ConfigJogo()
    static ConfigJogo()
    {
        Console.WriteLine("Carregando configurações do jogo...");
        VidaInicial = 100;
        ManaInicial = 80;
        Idioma = "pt-BR";
    }
}
```

---

## Object Initializers (C# 3+) — Construção sem construtor

```csharp
class ConfigPersonagem
{
    public string Nome     { get; set; } = "Herói";
    public string Classe   { get; set; } = "Guerreiro";
    public int Nivel       { get; set; } = 1;
    public bool Tutorial   { get; set; } = true;
}

// Sem construtor customizado — usa object initializer
var config = new ConfigPersonagem
{
    Nome    = "Arthas",
    Classe  = "Paladino",
    Nivel   = 10,
    Tutorial = false
};
```

---

## Required properties (C# 11+)

```csharp
class Heroi
{
    // 'required' força que seja inicializado no new
    public required string Nome  { get; init; }
    public required string Classe { get; init; }
    public int Nivel { get; init; } = 1;
}

// DEVE informar Nome e Classe (compilador garante)
var h1 = new Heroi { Nome = "Arthas", Classe = "Guerreiro" };
// var h2 = new Heroi { Nome = "Jaina" }; ← ERRO de compilação! Classe é obrigatório
```

---

## Primary Constructors (C# 12+)

```csharp
// Forma ultra-compacta de declarar classe com construtor
class Monstro(string nome, int hp, int forca)
{
    public string Nome  => nome;
    public int Hp       { get; private set; } = hp;
    public int Forca    => forca;
    public bool Vivo    => Hp > 0;

    public void ReceberDano(int dano) => Hp = Math.Max(0, Hp - dano);
}

var goblin = new Monstro("Goblin", 40, 8);
Console.WriteLine(goblin.Nome); // "Goblin"
```

---

## 🧪 Exercícios

1. Crie a classe `Masmorra` com construtores que aceitam: apenas o nome, nome + nível mínimo, e completo (com lista de inimigos)
2. Crie uma classe `Jogador` com construtor que lê os dados do console (nome, classe) e valida as entradas
3. Use `required` para criar uma classe `QuestRecompensa` onde Ouro e XP são obrigatórios
4. **Desafio**: Crie um "Factory Method" estático na classe `Heroi` com métodos como `Heroi.CriarGuerreiro("nome")`, `Heroi.CriarMago("nome")`, cada um inicializando os stats corretos
