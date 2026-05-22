# 🏛️ Classes e Objetos — A Grande Boss Fight da OOP

## Por que Orientação a Objetos?

Até agora usamos variáveis e métodos soltos. À medida que o jogo cresce, isso vira um caos. OOP organiza o código em **objetos** que representam conceitos reais.

Sem OOP:
```csharp
string nomeHeroi = "Arthas"; int hpHeroi = 100; int forcaHeroi = 15;
string nomeInimigo = "Goblin"; int hpInimigo = 50; int forcaInimigo = 8;
// Imagina para 20 personagens...
```

Com OOP:
```csharp
var heroi   = new Personagem("Arthas", 100, 15);
var inimigo = new Personagem("Goblin", 50, 8);
```

---

## Definindo uma classe

```csharp
class Personagem
{
    // Campos (dados internos)
    public string Nome;
    public int Hp;
    public int HpMaximo;
    public int Forca;
    public int Nivel;

    // Construtor — executado ao criar o objeto
    public Personagem(string nome, int hp, int forca)
    {
        Nome      = nome;
        HpMaximo  = hp;
        Hp        = hp;   // começa com HP cheio
        Forca     = forca;
        Nivel     = 1;
    }

    // Métodos — comportamentos do objeto
    public bool EstaVivo() => Hp > 0;

    public int Atacar(Personagem alvo)
    {
        int dano = Math.Max(1, Forca - alvo.Forca / 2 + Random.Shared.Next(-3, 4));
        alvo.ReceberDano(dano);
        return dano;
    }

    public void ReceberDano(int dano)
    {
        Hp = Math.Max(0, Hp - dano);
    }

    public void Curar(int quantidade)
    {
        Hp = Math.Min(HpMaximo, Hp + quantidade);
    }

    public void ExibirStatus()
    {
        Console.ForegroundColor = Hp < HpMaximo * 0.3 ? ConsoleColor.Red : ConsoleColor.Green;
        Console.WriteLine($"[{Nome,-15}] HP: {Hp,3}/{HpMaximo,3} | Força: {Forca} | Nível: {Nivel}");
        Console.ResetColor();
    }
}
```

---

## Criando objetos (instâncias)

```csharp
// 'new' cria uma instância da classe na memória
Personagem heroi   = new Personagem("Arthas", 100, 18);
Personagem goblin  = new Personagem("Goblin", 50, 10);
Personagem dragao  = new Personagem("Dragão Ancião", 500, 35);

// Acessando campos e métodos com .
Console.WriteLine(heroi.Nome);    // "Arthas"
heroi.ExibirStatus();

int dano = heroi.Atacar(goblin);
Console.WriteLine($"⚔️  {heroi.Nome} causou {dano} dano em {goblin.Nome}!");

if (!goblin.EstaVivo())
    Console.WriteLine($"💀 {goblin.Nome} foi derrotado!");
```

---

## Múltiplos objetos — Gerenciando o dungeon

```csharp
// Lista de inimigos
List<Personagem> sala = new()
{
    new Personagem("Goblin",   40,  8),
    new Personagem("Orc",      70, 12),
    new Personagem("Kobold",   25,  6),
};

// Herói ataca todos os inimigos vivos
foreach (Personagem inimigo in sala)
{
    if (inimigo.EstaVivo())
    {
        int dano = heroi.Atacar(inimigo);
        Console.WriteLine($"{heroi.Nome} → {inimigo.Nome}: -{dano} HP");
    }
}

// Conta sobreviventes
int vivos = sala.Count(i => i.EstaVivo());
Console.WriteLine($"\nInimigos ainda vivos: {vivos}/{sala.Count}");
```

---

## Classe vs Struct

```csharp
// Class — tipo por referência (heap)
class PontoClass { public int X, Y; }

// Struct — tipo por valor (stack), leve e imutável
struct PontoStruct { public int X, Y; }

PontoClass p1 = new() { X = 1, Y = 2 };
PontoClass p2 = p1;         // ambos apontam para o mesmo objeto!
p2.X = 99;
Console.WriteLine(p1.X);   // 99 — o original mudou!

PontoStruct s1 = new() { X = 1, Y = 2 };
PontoStruct s2 = s1;        // cópia real dos valores
s2.X = 99;
Console.WriteLine(s1.X);   // 1 — original não mudou
```

| | `class` | `struct` |
|-|---------|----------|
| Armazenamento | heap | stack |
| Passagem | referência | valor (cópia) |
| Pode ser null | Sim | Não (sem nullable) |
| Use para | Objetos complexos | Dados pequenos (Point, Color) |

---

## `this` — Referência ao próprio objeto

```csharp
class Personagem
{
    public string Nome;
    private int _hp;

    public Personagem(string nome)
    {
        this.Nome = nome; // this clarifica que é o campo, não o parâmetro
    }

    // Encadeamento de métodos (fluent interface)
    public Personagem ComHp(int hp)
    {
        _hp = hp;
        return this; // retorna o próprio objeto
    }
}

// Agora você pode encadear:
var heroi = new Personagem("Arthas").ComHp(100);
```

---

## `ToString()` — Representação textual

```csharp
class Personagem
{
    public string Nome;
    public int Nivel;
    public int Hp;

    // Sobrescrever ToString para debug e exibição
    public override string ToString()
        => $"{Nome} (Nível {Nivel}) — HP: {Hp}";
}

var heroi = new Personagem { Nome = "Arthas", Nivel = 15, Hp = 75 };
Console.WriteLine(heroi);          // chama ToString() automaticamente
// "Arthas (Nível 15) — HP: 75"
```

---

## 🧪 Exercícios

1. Crie a classe `Item` com: Nome, Tipo (Arma/Armadura/Consumível), Valor, Raridade
2. Crie a classe `Dungeon` com: Nome, Nível Mínimo, lista de `Personagem` inimigos, e métodos `AdicionarInimigo`, `TodosMortos`
3. Monte um mini-jogo: herói luta contra todos os inimigos de uma sala um por um
4. **Desafio**: Crie uma classe `Inventario` com capacidade máxima, que gerencia uma lista de `Item` com métodos `Adicionar`, `Remover`, `BuscarPorTipo`
