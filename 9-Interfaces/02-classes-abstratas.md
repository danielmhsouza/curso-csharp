# 🗿 Classes Abstratas — O Esqueleto do Personagem

## O que é uma classe abstrata?

Uma classe abstrata é uma **classe incompleta** que define a estrutura mas deixa detalhes para as subclasses preencherem. Você **não pode** criar uma instância diretamente.

É como um "template" de personagem: define que todo personagem tem HP e pode atacar, mas cada tipo define *como* ataca.

---

## Definindo uma classe abstrata

```csharp
abstract class EntidadeDeBatalha
{
    // Campos e propriedades concretos (herdados normalmente)
    public string Nome       { get; protected set; } = "";
    public int Hp            { get; protected set; }
    public int HpMaximo      { get; protected set; }
    public bool EstaVivo     => Hp > 0;

    protected EntidadeDeBatalha(string nome, int hp)
    {
        Nome     = nome;
        HpMaximo = hp;
        Hp       = hp;
    }

    // Método concreto — implementação padrão disponível para todos
    public void ReceberDano(int dano)
    {
        Hp = Math.Max(0, Hp - dano);
        if (!EstaVivo) AoMorrer(); // chama o método abstrato quando morre
    }

    public void Curar(int quantidade)
        => Hp = Math.Min(HpMaximo, Hp + quantidade);

    // Métodos ABSTRATOS — sem implementação, obrigatórios nas subclasses
    public abstract int Atacar(EntidadeDeBatalha alvo);
    public abstract string GetDescricaoAtaque();
    protected abstract void AoMorrer();

    // Método virtual — tem implementação padrão mas pode ser sobrescrito
    public virtual void ExibirStatus()
    {
        Console.WriteLine($"[{Nome}] HP: {Hp}/{HpMaximo}");
    }

    public override string ToString() => $"{Nome} (HP: {Hp}/{HpMaximo})";
}
```

---

## Implementando as subclasses

```csharp
class Guerreiro : EntidadeDeBatalha
{
    public int Forca    { get; private set; }
    public int Escudos  { get; private set; } = 3; // escudos bloqueia ataques

    public Guerreiro(string nome, int forca) : base(nome, hp: 150)
    {
        Forca = forca;
    }

    // Implementa o método abstrato — OBRIGATÓRIO
    public override int Atacar(EntidadeDeBatalha alvo)
    {
        int dano = Forca + Random.Shared.Next(1, 11);
        alvo.ReceberDano(dano);
        return dano;
    }

    public override string GetDescricaoAtaque() => "⚔️  Golpe de Espada";

    protected override void AoMorrer()
        => Console.WriteLine($"💀 {Nome} caiu gloriosamente em batalha!");

    // Sobrescreve o virtual para adicionar mais info
    public override void ExibirStatus()
    {
        base.ExibirStatus(); // chama a versão da classe abstrata
        Console.WriteLine($"  Força: {Forca} | Escudos: {Escudos}");
    }
}

class Necromante : EntidadeDeBatalha
{
    private int _almasAbsorvidas = 0;

    public Necromante(string nome) : base(nome, hp: 80) { }

    public override int Atacar(EntidadeDeBatalha alvo)
    {
        int dano = 20 + _almasAbsorvidas * 5; // mais forte com mais almas
        alvo.ReceberDano(dano);
        Curar(dano / 4); // drena vida!
        return dano;
    }

    public override string GetDescricaoAtaque() => "💀 Drenagem de Vida";

    protected override void AoMorrer()
    {
        Console.WriteLine($"☠️  {Nome} gritou: 'Vocês não podem me matar! Sou a morte!'");
        // Poderia implementar "ressurreição" aqui
    }
}
```

---

## Usando polimorfismo com a classe abstrata

```csharp
// Trabalha com EntidadeDeBatalha sem precisar saber o tipo exato
static void ExecutarRodada(EntidadeDeBatalha atacante, EntidadeDeBatalha alvo)
{
    Console.WriteLine($"\n{atacante.Nome} usa {atacante.GetDescricaoAtaque()}!");
    int dano = atacante.Atacar(alvo);
    Console.WriteLine($"  → {dano} de dano em {alvo.Nome}!");
    alvo.ExibirStatus();
}

var guerreiro = new Guerreiro("Arthas", forca: 20);
var necromante = new Necromante("Kel'Thuzad");

ExecutarRodada(guerreiro, necromante);
ExecutarRodada(necromante, guerreiro);

// Não pode criar instância direta!
// var entidade = new EntidadeDeBatalha("X", 100); ← ERRO de compilação
```

---

## Classe abstrata vs Interface — Quando usar cada um?

```
Pergunta 1: "É uma relação É-UM?"
  Goblin É UM Inimigo → Classe abstrata (herança)
  Goblin PODE SER atacado → Interface (capacidade)

Pergunta 2: "Precisa de estado (campos) compartilhado?"
  Sim → Classe abstrata
  Não → Interface

Pergunta 3: "Pode herdar de múltiplas origens?"
  Sim, herança múltipla → Interface
  Não, hierarquia única → Classe abstrata
```

---

## Template Method Pattern — Padrão comum com classe abstrata

```csharp
abstract class Missao
{
    public string Nome { get; protected set; } = "";

    // Template method — define o algoritmo geral
    public void Executar(Heroi heroi)
    {
        Console.WriteLine($"=== Missão: {Nome} ===");
        if (!VerificarRequisitos(heroi)) { Console.WriteLine("❌ Requisitos não atendidos"); return; }
        IniciarMissao(heroi);
        ExecutarObjetivo(heroi);  // cada missão define isso
        DarRecompensa(heroi);
        Console.WriteLine("✅ Missão concluída!");
    }

    protected virtual bool VerificarRequisitos(Heroi heroi) => heroi.Nivel >= 1;
    protected virtual void IniciarMissao(Heroi heroi) => Console.WriteLine("Missão iniciada!");
    protected abstract void ExecutarObjetivo(Heroi heroi);
    protected abstract void DarRecompensa(Heroi heroi);
}
```

---

## 🧪 Exercícios

1. Crie a hierarquia `MagiaDeCombate` (abstrata) → `MagiaDeAtaque`, `MagiaDeCura`, `MagiaDeDebuff`
2. Implemente `EntidadeDeAmbiente` (abstrata): `Armadilha`, `Totem`, `FonteDeCura` — cada uma reage diferente ao herói passar por cima
3. Use o Template Method para criar `TipoDungeon` com subclasses `DungeonDeGelo`, `DungeonDeFogo`, `DungeonMaldita`
4. **Desafio**: Implemente um sistema de "comportamento de IA" com classe abstrata `ComportamentoInimigo` e subclasses: Agressivo, Defensivo, Covarde, Berserk
