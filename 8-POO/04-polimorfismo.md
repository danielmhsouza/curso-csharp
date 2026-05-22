# 🎭 Polimorfismo — O Mesmo Método, Comportamentos Diferentes

## O que é polimorfismo?

"Poli" = muitos, "morphos" = formas. O mesmo método, chamado em objetos diferentes, executa comportamentos diferentes.

É como a tecla "A" num jogo: para o Guerreiro é um golpe de espada, para o Mago é uma bola de fogo, para o Arqueiro é uma flecha — mas todos respondem ao mesmo "Atacar".

---

## Virtual e Override — O Mecanismo Central

```csharp
class Personagem
{
    public string Nome { get; protected set; } = "";
    public int Hp { get; protected set; } = 100;
    public int Forca { get; protected set; } = 10;
    public int Defesa { get; protected set; } = 5;

    // virtual — pode ser sobrescrito por classes filhas
    public virtual string GetTipoAtaque() => "Ataque Físico";

    public virtual int CalcularDano(Personagem alvo)
    {
        return Math.Max(1, Forca - alvo.Defesa);
    }

    public virtual void AoMorrer()
    {
        Console.WriteLine($"💀 {Nome} foi derrotado.");
    }
}

class Guerreiro : Personagem
{
    public override string GetTipoAtaque() => "⚔️  Golpe de Espada";

    public override int CalcularDano(Personagem alvo)
    {
        int danoBase = base.CalcularDano(alvo);       // aproveita a lógica do pai
        bool critico = Random.Shared.Next(1, 6) == 1; // 20% de crítico
        return critico ? danoBase * 2 : danoBase;
    }
}

class Mago : Personagem
{
    public int Mana { get; private set; } = 100;

    public override string GetTipoAtaque() => "🔥 Bola de Fogo";

    public override int CalcularDano(Personagem alvo)
    {
        // Mágica ignora defesa física!
        int danoMagico = Forca * 3;
        Mana -= 20;
        return danoMagico;
    }
}

class Arqueiro : Personagem
{
    public override string GetTipoAtaque() => "🏹 Flecha Perfurante";

    public override int CalcularDano(Personagem alvo)
    {
        // Perfura 50% da defesa
        int defesaEfetiva = alvo.Defesa / 2;
        return Math.Max(1, Forca - defesaEfetiva + Random.Shared.Next(0, 8));
    }
}
```

---

## Polimorfismo em ação

```csharp
// A "mágica" do polimorfismo: tratamos todos como Personagem
List<Personagem> equipe = new()
{
    new Guerreiro { Nome = "Arthas" },
    new Mago      { Nome = "Jaina"  },
    new Arqueiro  { Nome = "Sylvanas" },
};

Personagem boss = new Personagem { Nome = "Troll Boss", Hp = 200, Defesa = 8 };

Console.WriteLine("=== RODADA DE ATAQUE ===\n");

foreach (Personagem heroi in equipe)
{
    // O compilador chama o CalcularDano CORRETO para cada tipo!
    int dano = heroi.CalcularDano(boss);
    Console.WriteLine($"{heroi.GetTipoAtaque()} — {heroi.Nome} causou {dano} dano");
}
```

---

## Polimorfismo com classes abstratas

Classes abstratas não podem ser instanciadas — apenas herdadas:

```csharp
abstract class Habilidade
{
    public string Nome  { get; protected set; } = "";
    public int CustoMana { get; protected set; }

    // Método abstrato — OBRIGATÓRIO implementar na subclasse
    public abstract int Executar(Personagem caster, Personagem alvo);

    // Método concreto — pode ser herdado diretamente
    public bool PodeUsar(int manaAtual) => manaAtual >= CustoMana;

    public override string ToString() => $"{Nome} (Mana: {CustoMana})";
}

class GolpePoderoso : Habilidade
{
    public GolpePoderoso() { Nome = "Golpe Poderoso"; CustoMana = 10; }

    public override int Executar(Personagem caster, Personagem alvo)
    {
        int dano = caster.Forca * 3;
        Console.WriteLine($"⚔️  {caster.Nome} usa {Nome}!");
        return dano;
    }
}

class CuraBenesser : Habilidade
{
    public CuraBenesser() { Nome = "Cura Benesse"; CustoMana = 25; }

    public override int Executar(Personagem caster, Personagem alvo)
    {
        int cura = 50;
        Console.WriteLine($"💚 {caster.Nome} usa {Nome} em {alvo.Nome}!");
        return -cura; // negativo = cura
    }
}
```

---

## Late binding — O compilador decide em runtime

```csharp
// Mesmo declarando como Personagem, o método correto é chamado em runtime
Personagem p = new Guerreiro { Nome = "Arthas", Forca = 20, Defesa = 10 };

// Chama Guerreiro.GetTipoAtaque(), não Personagem.GetTipoAtaque()!
Console.WriteLine(p.GetTipoAtaque()); // "⚔️  Golpe de Espada"
```

---

## Covariance — Trabalhando com coleções

```csharp
// Polimorfismo com coleções
void ProcessarAtaques(IEnumerable<Personagem> atacantes, Personagem alvo)
{
    foreach (var atacante in atacantes)
    {
        int dano = atacante.CalcularDano(alvo); // polimorfismo!
        Console.WriteLine($"{atacante.Nome}: {atacante.GetTipoAtaque()} → {dano} dano");
    }
}

// Passa uma lista de Guerreiros onde IEnumerable<Personagem> é esperado
List<Guerreiro> guerreiros = new() { /* ... */ };
ProcessarAtaques(guerreiros, boss); // funciona por covariância!
```

---

## 🧪 Exercícios

1. Crie 3 tipos de inimigos com `CalcularDano` diferente: Goblin (fraco mas ataca 2x), Troll (forte e lento), Vampiro (cura ao atacar)
2. Crie um `ImprimirInfos()` polimórfico: Guerreiro exibe stats físicos, Mago exibe slots de magia, Arqueiro exibe flechas
3. Implemente `AoMorrer()` diferente para cada tipo: Goblin deixa ouro, Boss ativa segunda fase, Zumbi ressuscita com 50% HP
4. **Desafio**: Crie um sistema de "habilidades" com classe abstrata `Habilidade` e pelo menos 5 especializações com efeitos únicos
