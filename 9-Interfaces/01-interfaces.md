# 📜 Interfaces — Contratos no Mundo do Jogo

## O que é uma Interface?

Uma interface é um **contrato**: qualquer classe que implementar essa interface **garante** ter aqueles métodos e propriedades.

É como um certificado: se algo tem certificado de "Atacável", você sabe que pode chamar `.Atacar()` nele — sem precisar saber o que é exatamente.

```csharp
// Interface — define O QUE, não O COMO
interface IAtacavel
{
    int ReceberDano(int dano);
    bool EstaVivo { get; }
}

interface IAtacante
{
    int Atacar(IAtacavel alvo);
    int Forca { get; }
}

interface ICuravel
{
    void Curar(int quantidade);
    int Hp { get; }
    int HpMaximo { get; }
}
```

---

## Implementando interfaces

```csharp
class Heroi : IAtacante, IAtacavel, ICuravel
{
    public string Nome      { get; private set; }
    public int Forca        { get; private set; }
    public int Hp           { get; private set; }
    public int HpMaximo     { get; private set; }
    public bool EstaVivo    => Hp > 0;

    public Heroi(string nome, int hp, int forca)
    {
        Nome     = nome;
        HpMaximo = hp;
        Hp       = hp;
        Forca    = forca;
    }

    // IAtacante
    public int Atacar(IAtacavel alvo)
    {
        int dano = Forca + Random.Shared.Next(1, 6);
        return alvo.ReceberDano(dano);
    }

    // IAtacavel
    public int ReceberDano(int dano)
    {
        int danoReal = Math.Max(1, dano);
        Hp = Math.Max(0, Hp - danoReal);
        return danoReal;
    }

    // ICuravel
    public void Curar(int quantidade)
    {
        Hp = Math.Min(HpMaximo, Hp + quantidade);
    }
}
```

---

## Polimorfismo via interfaces — O superpoder real

```csharp
// Qualquer IAtacavel pode ser alvo — não importa se é herói, monstro ou destrutível
interface IAtacavel
{
    int ReceberDano(int dano);
    bool EstaVivo { get; }
    string Nome { get; }
}

class Goblin : IAtacavel
{
    public string Nome { get; private set; }
    public bool EstaVivo => Hp > 0;
    private int Hp;

    public Goblin(string nome) { Nome = nome; Hp = 40; }

    public int ReceberDano(int dano)
    {
        Hp = Math.Max(0, Hp - dano);
        return dano;
    }
}

class BauDeTesouro : IAtacavel  // Um baú também pode ser atacado (para abrir!)
{
    public string Nome { get; private set; } = "Baú";
    public bool EstaVivo => !Aberto;
    private bool Aberto = false;
    private int Durabilidade = 50;

    public int ReceberDano(int dano)
    {
        Durabilidade -= dano;
        if (Durabilidade <= 0)
        {
            Aberto = true;
            Console.WriteLine("🔓 O baú foi aberto! Você encontrou 200 de ouro!");
        }
        return dano;
    }
}

// Herói pode atacar QUALQUER IAtacavel
static void RealizarAtaque(IAtacante atacante, IAtacavel alvo)
{
    if (!alvo.EstaVivo) { Console.WriteLine($"{alvo.Nome} já está destruído!"); return; }

    int dano = atacante.Atacar(alvo);
    Console.WriteLine($"{atacante} atacou {alvo.Nome}: {dano} de dano");

    if (!alvo.EstaVivo)
        Console.WriteLine($"💀 {alvo.Nome} foi destruído!");
}
```

---

## Interfaces com implementação default (C# 8+)

```csharp
interface IExibivel
{
    string Nome { get; }
    int Nivel { get; }

    // Implementação default — classe pode sobrescrever ou não
    void ExibirInfo()
    {
        Console.WriteLine($"[{Nome}] Nível {Nivel}");
    }
}
```

---

## Interface vs Classe Abstrata

| | Interface | Classe Abstrata |
|-|-----------|-----------------|
| Herança múltipla | ✅ Pode implementar várias | ❌ Apenas uma |
| Estado (campos) | ❌ Não tem | ✅ Pode ter |
| Construtor | ❌ Não tem | ✅ Pode ter |
| Modificadores de acesso | Tudo `public` | Qualquer |
| Use quando | Define "o que pode fazer" | Define "o que é" |

```csharp
// Correto: Uma classe pode implementar MÚLTIPLAS interfaces
class Paladino : Personagem,    // herança única (classe)
                 IAtacante,     // implementa interface
                 ICuravel,      // implementa outra interface
                 ISagrado       // e outra!
{ ... }
```

---

## 🧪 Exercícios

1. Crie `ISalvavel` com `Serializar()` e `Carregar(string dados)`. Implemente em `Heroi` e `ConfigJogo`
2. Crie `IOrdenavel` com `int GetPrioridade()`. Implemente em `Missao`, `Item` e `Inimigo` para ordenar listas mistas
3. Refatore o código de batalha para usar apenas `IAtacante` e `IAtacavel` — faça herói vs goblin vs boss funcionar sem saber os tipos exatos
4. **Desafio**: Crie um "sistema de plugins" com interface `IEfeitoDeStatus` (Veneno, Regeneração, Queimadura, etc.) onde cada um tem `AplicarPorTurno(ref int hp)` e `TurnosRestantes`
