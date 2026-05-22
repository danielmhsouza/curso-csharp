# 🔒 Encapsulamento e Propriedades

## O problema dos campos públicos

```csharp
class Personagem
{
    public int Hp; // Público — qualquer um pode fazer isso:
}

var heroi = new Personagem();
heroi.Hp = -9999; // ← Isso não deveria ser possível!
heroi.Hp = 999999; // ← Nem isso!
```

Encapsulamento é **esconder os dados internos** e expor apenas o que é necessário, com validações.

---

## Propriedades — A solução elegante

```csharp
class Personagem
{
    // Campo privado — o dado real
    private int _hp;
    private int _hpMaximo;

    // Propriedade pública — controla o acesso
    public int HpMaximo
    {
        get => _hpMaximo;
        init => _hpMaximo = Math.Max(1, value); // init: só no construtor
    }

    public int Hp
    {
        get => _hp;
        set
        {
            // Lógica de validação aqui
            _hp = Math.Clamp(value, 0, _hpMaximo);
            // Math.Clamp garante que hp fica entre 0 e hpMaximo
        }
    }

    // Propriedade calculada (sem campo backing)
    public bool EstaVivo => Hp > 0;
    public double PorcentagemHp => (double)Hp / HpMaximo;
    public string StatusHp => PorcentagemHp switch
    {
        > 0.75 => "Saudável",
        > 0.50 => "Levemente Ferido",
        > 0.25 => "Gravemente Ferido",
        > 0    => "⚠️  CRÍTICO",
        _      => "💀 Morto"
    };
}
```

---

## Auto-properties — Forma simplificada

Quando não precisa de validação:

```csharp
class Item
{
    // Auto-property — compilador cria o campo backing automaticamente
    public string Nome { get; set; } = "Sem nome";
    public int Valor { get; set; }
    public string Tipo { get; set; } = "Geral";

    // Somente leitura (set privado)
    public int Id { get; private set; }

    // Somente no construtor (init-only, C# 9+)
    public DateTime CriadoEm { get; init; } = DateTime.Now;
}

var espada = new Item
{
    Nome  = "Espada Longa",
    Valor = 200,
    Tipo  = "Arma"
};

Console.WriteLine(espada.Nome);   // "Espada Longa"
// espada.Id = 5; ← ERRO! set é private
```

---

## Modificadores de acesso

```csharp
class Personagem
{
    public    string Nome      { get; set; } = ""; // acessível de qualquer lugar
    private   int _xpInterno;                      // apenas dentro da classe
    protected int Nivel        { get; set; }       // classe + subclasses
    internal  string Regiao    { get; set; } = ""; // apenas no mesmo assembly

    private void CalcularStats() { } // método interno
    public  void ExibirStatus()  { } // método público
}
```

| Modificador | Quem acessa |
|-------------|-------------|
| `public` | Qualquer código |
| `private` | Apenas a própria classe |
| `protected` | A classe e suas subclasses |
| `internal` | Código no mesmo projeto |
| `protected internal` | Subclasses OU mesmo projeto |
| `private protected` | Subclasses dentro do mesmo projeto |

---

## Membros estáticos — Dados da classe, não do objeto

```csharp
class Personagem
{
    // Campo estático — compartilhado entre TODAS as instâncias
    public static int TotalPersonagensCriados { get; private set; } = 0;
    public static int NivelMaximo = 99;

    public string Nome { get; set; } = "";

    public Personagem(string nome)
    {
        Nome = nome;
        TotalPersonagensCriados++; // conta cada novo personagem criado
    }

    // Método estático — não acessa campos de instância
    public static bool NivelValido(int nivel) => nivel >= 1 && nivel <= NivelMaximo;
}

var p1 = new Personagem("Arthas");
var p2 = new Personagem("Jaina");
var p3 = new Personagem("Thrall");

Console.WriteLine(Personagem.TotalPersonagensCriados); // 3
Console.WriteLine(Personagem.NivelValido(50));         // true
```

---

## Exemplo completo: Classe Personagem encapsulada

```csharp
class Personagem
{
    private int _hp;
    private int _mana;

    public string Nome     { get; private set; }
    public string Classe   { get; private set; }
    public int Nivel       { get; private set; } = 1;
    public int HpMaximo    { get; private set; }
    public int ManaMaxima  { get; private set; }
    public int Forca       { get; private set; }
    public int Defesa      { get; private set; }

    public int Hp
    {
        get => _hp;
        private set => _hp = Math.Clamp(value, 0, HpMaximo);
    }

    public int Mana
    {
        get => _mana;
        private set => _mana = Math.Clamp(value, 0, ManaMaxima);
    }

    public bool EstaVivo => Hp > 0;

    public Personagem(string nome, string classe)
    {
        Nome    = nome;
        Classe  = classe;

        // Stats baseados na classe
        (HpMaximo, ManaMaxima, Forca, Defesa) = classe switch
        {
            "Guerreiro" => (150, 40,  20, 15),
            "Mago"      => (80,  150, 8,  5),
            "Arqueiro"  => (100, 80,  15, 10),
            _           => (100, 80,  12, 8)
        };

        Hp   = HpMaximo;
        Mana = ManaMaxima;
    }

    public int ReceberAtaque(int ataque)
    {
        int dano = Math.Max(1, ataque - Defesa);
        Hp -= dano;
        return dano;
    }

    public void Curar(int quantidade) => Hp += quantidade;
    public bool GastarMana(int custo)
    {
        if (Mana < custo) return false;
        Mana -= custo;
        return true;
    }

    public override string ToString()
        => $"{Nome} ({Classe} Lv.{Nivel}) HP:{Hp}/{HpMaximo} MP:{Mana}/{ManaMaxima}";
}
```

---

## 🧪 Exercícios

1. Adicione validação na propriedade `Nivel`: não pode ser menor que 1 nem maior que 99
2. Adicione uma propriedade `XP` com `set` que automaticamente chama `SubirNivel()` quando XP >= 100
3. Crie uma propriedade calculada `PodeAtacar` que verifica se o personagem está vivo E não está paralisado
4. **Desafio**: Implemente uma propriedade `Equipamento` que ao ser `set`, recalcula automaticamente os stats de Força e Defesa do personagem
