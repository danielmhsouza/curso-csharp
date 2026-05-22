# 🧬 Herança — Especializando Personagens

## O que é herança?

Herança permite que uma classe **herde** campos, propriedades e métodos de outra. A classe filha **é um tipo** da classe pai.

```
Personagem (base)
├── Heroi (filho)
│   ├── Guerreiro (neto)
│   ├── Mago (neto)
│   └── Arqueiro (neto)
└── Inimigo (filho)
    ├── Goblin (neto)
    └── Boss (neto)
```

---

## Classe base

```csharp
class Personagem
{
    public string Nome       { get; protected set; }
    public int Hp            { get; protected set; }
    public int HpMaximo      { get; protected set; }
    public int Forca         { get; protected set; }
    public int Defesa        { get; protected set; }
    public bool EstaVivo     => Hp > 0;

    public Personagem(string nome, int hp, int forca, int defesa)
    {
        Nome     = nome;
        HpMaximo = hp;
        Hp       = hp;
        Forca    = forca;
        Defesa   = defesa;
    }

    public virtual int Atacar(Personagem alvo)
    {
        int dano = Math.Max(1, Forca - alvo.Defesa + Random.Shared.Next(-3, 4));
        alvo.ReceberDano(dano);
        return dano;
    }

    public void ReceberDano(int dano)
    {
        Hp = Math.Max(0, Hp - dano);
    }

    public virtual void ExibirStatus()
    {
        Console.WriteLine($"[{Nome,-15}] HP: {Hp}/{HpMaximo}");
    }
}
```

---

## Classes filhas — Especializações

```csharp
class Heroi : Personagem  // ": Personagem" = herda de Personagem
{
    public int Mana      { get; private set; }
    public int ManaMaxima { get; private set; }
    public int Nivel     { get; private set; } = 1;
    public int Xp        { get; private set; }

    // 'base(...)' chama o construtor do pai
    public Heroi(string nome) : base(nome, hp: 100, forca: 15, defesa: 10)
    {
        ManaMaxima = 80;
        Mana = 80;
    }

    public void GanharXp(int quantidade)
    {
        Xp += quantidade;
        if (Xp >= Nivel * 100)
        {
            Xp = 0;
            Nivel++;
            Forca  += 2;
            Defesa += 1;
            HpMaximo += 15;
            Hp = HpMaximo; // cura ao subir de nível!
            Console.WriteLine($"🌟 {Nome} subiu para o nível {Nivel}!");
        }
    }

    // override — sobrescreve o método do pai
    public override void ExibirStatus()
    {
        base.ExibirStatus(); // chama a versão do pai
        Console.WriteLine($"  Nível: {Nivel} | XP: {Xp}/{Nivel * 100} | Mana: {Mana}/{ManaMaxima}");
    }
}

class Goblin : Personagem
{
    public int Ouro { get; private set; }

    public Goblin(string nome, int ouro = 10)
        : base(nome, hp: 40, forca: 8, defesa: 3)
    {
        Ouro = ouro;
    }

    // Goblins atacam duas vezes!
    public override int Atacar(Personagem alvo)
    {
        int dano1 = base.Atacar(alvo); // primeiro ataque (usa lógica do pai)
        int dano2 = 0;

        if (alvo.EstaVivo && Random.Shared.Next(2) == 0) // 50% de segundo ataque
        {
            dano2 = base.Atacar(alvo);
            Console.WriteLine($"  ⚡ {Nome} atacou novamente!");
        }

        return dano1 + dano2;
    }
}

class BossDragao : Personagem
{
    private int _turno = 0;

    public BossDragao() : base("Dragão Ancião", hp: 500, forca: 30, defesa: 20) { }

    public override int Atacar(Personagem alvo)
    {
        _turno++;

        // A cada 3 turnos, usa baforada de fogo!
        if (_turno % 3 == 0)
        {
            int danoFogo = 50;
            alvo.ReceberDano(danoFogo);
            Console.WriteLine($"🔥 {Nome} usou BAFORADA DE FOGO! {danoFogo} de dano!");
            return danoFogo;
        }

        return base.Atacar(alvo);
    }
}
```

---

## `is` e `as` — Verificando tipos em tempo de execução

```csharp
List<Personagem> entidades = new()
{
    new Heroi("Arthas"),
    new Goblin("Goblin Vermelho"),
    new BossDragao(),
    new Goblin("Goblin Azul", ouro: 50),
};

foreach (Personagem p in entidades)
{
    if (p is Goblin goblin)  // pattern matching com cast automático
    {
        Console.WriteLine($"💰 {goblin.Nome} carrega {goblin.Ouro} de ouro");
    }
    else if (p is BossDragao)
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine($"🐉 BOSS ENCONTRADO: {p.Nome}!");
        Console.ResetColor();
    }
    else if (p is Heroi heroi)
    {
        Console.WriteLine($"⚔️  Herói: {heroi.Nome} (Nível {heroi.Nivel})");
    }
}
```

---

## Sealed — Bloqueando herança

```csharp
// 'sealed' impede que outras classes herdem desta
sealed class ItemUnico : Item
{
    // Ninguém pode herdar de ItemUnico
}
```

---

## 🧪 Exercícios

1. Crie `Mago : Heroi` que sobrescreve `Atacar` para usar magia (custa mana, ignora defesa)
2. Crie `Arqueiro : Heroi` com um ataque especial de longa distância que acerta todos os inimigos
3. Crie `BossLich : Personagem` que se cura 10 HP por turno e tem um ataque especial a cada 5 turnos
4. **Desafio**: Implemente uma hierarquia de itens: `Item → ItemEquipavel → Arma/Armadura` e `Item → ItemConsumivel → Pocao/Tocha`, onde cada tipo tem comportamento diferente ao ser "usado"
