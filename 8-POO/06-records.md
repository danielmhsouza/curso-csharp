# 📐 Records — Dados Imutáveis com Superpoderes

## O que é um Record?

Records (C# 9+) são tipos otimizados para **representar dados**. Diferente de classes, eles:
- São **imutáveis por padrão**
- Têm `==` e `!=` por valor (não por referência)
- Têm `ToString()` automático
- Suportam `with` para "clonar com alterações"

Perfeito para: fichas de personagem, configurações, resultados de batalha, dados de save.

---

## Record básico

```csharp
// Forma compacta (positional record)
record Personagem(string Nome, string Classe, int Nivel, int Hp);

// Equivale a uma classe com:
// - construtor, propriedades init-only, ToString, Equals, GetHashCode

var arthas = new Personagem("Arthas", "Guerreiro", 15, 100);
var jaina  = new Personagem("Jaina",  "Maga",      12,  80);

Console.WriteLine(arthas); // Personagem { Nome = Arthas, Classe = Guerreiro, Nivel = 15, Hp = 100 }
```

---

## Igualdade por valor

```csharp
var p1 = new Personagem("Arthas", "Guerreiro", 15, 100);
var p2 = new Personagem("Arthas", "Guerreiro", 15, 100);
var p3 = new Personagem("Jaina",  "Maga",      12,  80);

Console.WriteLine(p1 == p2); // TRUE  — mesmos valores!
Console.WriteLine(p1 == p3); // False

// Com class normal, p1 == p2 seria False (compara referências)
```

---

## `with` — Criando variações

Como records são imutáveis, `with` cria uma **cópia com algumas alterações**:

```csharp
var heroiBase = new Personagem("Arthas", "Guerreiro", 1, 100);

// Herói após subir de nível — não modifica o original!
var heroiNivel2 = heroiBase with { Nivel = 2, Hp = 115 };
var heroiNivel3 = heroiNivel2 with { Nivel = 3, Hp = 130 };

Console.WriteLine(heroiBase);   // Nivel = 1, Hp = 100
Console.WriteLine(heroiNivel2); // Nivel = 2, Hp = 115
Console.WriteLine(heroiNivel3); // Nivel = 3, Hp = 130
```

---

## Record com corpo (membros adicionais)

```csharp
record FichaPersonagem(string Nome, string Classe, int Nivel, int Hp, int HpMaximo)
{
    // Propriedade calculada
    public double PorcentagemHp => (double)Hp / HpMaximo;
    public bool EstaVivo => Hp > 0;

    // Método
    public string StatusResumido =>
        $"{Nome} ({Classe} Lv.{Nivel}) — {Hp}/{HpMaximo} HP";

    // Validação no construtor (init validation)
    public FichaPersonagem
    {
        if (string.IsNullOrWhiteSpace(Nome))
            throw new ArgumentException("Nome não pode ser vazio");
        if (Nivel < 1 || Nivel > 99)
            throw new ArgumentOutOfRangeException(nameof(Nivel));
    }
}

var ficha = new FichaPersonagem("Arthas", "Guerreiro", 15, 75, 100);
Console.WriteLine(ficha.StatusResumido);
// "Arthas (Guerreiro Lv.15) — 75/100 HP"
```

---

## Record Struct (C# 10+)

Para dados pequenos onde performance importa:

```csharp
// Record struct — armazenado na stack como struct
record struct Posicao(int X, int Y);

var pos = new Posicao(5, 3);
var novaPosicao = pos with { X = 6 }; // moveu para direita
Console.WriteLine(novaPosicao); // Posicao { X = 6, Y = 3 }
```

---

## Comparativo: class vs record vs struct

| | `class` | `record` | `struct` | `record struct` |
|-|---------|----------|----------|-----------------|
| Tipo | Referência | Referência | Valor | Valor |
| `==` padrão | Referência | Valor | Valor | Valor |
| `ToString()` | Necessita override | Automático | Necessita override | Automático |
| Mutabilidade | Mutável | Imutável (padrão) | Mutável | Imutável (padrão) |
| Use para | Objetos com comportamento | Dados/DTOs | Dados pequenos | Dados pequenos imutáveis |

---

## Uso prático: Resultado de batalha

```csharp
record ResultadoBatalha(
    string Vencedor,
    string Perdedor,
    int TurnosDecorridos,
    int DanoTotalCausado,
    int HpFinalVencedor)
{
    public bool FoiEpico => TurnosDecorridos >= 10 || HpFinalVencedor <= 10;
}

// Após cada batalha, cria um registro imutável do resultado
var resultado = new ResultadoBatalha(
    Vencedor:          "Arthas",
    Perdedor:          "Goblin Boss",
    TurnosDecorridos:  8,
    DanoTotalCausado:  234,
    HpFinalVencedor:   23);

Console.WriteLine(resultado);
Console.WriteLine($"Batalha épica? {resultado.FoiEpico}");

// Histórico de batalhas
List<ResultadoBatalha> historico = new();
historico.Add(resultado);
```

---

## 🧪 Exercícios

1. Crie um record `Drop(string Item, string Raridade, int Quantidade)` e use `with` para criar variações
2. Crie um record `SaveGame` com todos os dados necessários para salvar o estado do jogo
3. Crie um record `ConfiguracaoJogo(bool Musica, bool Sons, int Volume, string Dificuldade)` e mostre como usar `with` para alterar apenas a dificuldade
4. **Desafio**: Crie uma hierarquia de records: `EntidadeBase`, `EntidadeViva : EntidadeBase`, `Heroi : EntidadeViva`, `Inimigo : EntidadeViva`
