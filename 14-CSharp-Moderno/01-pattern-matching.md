# 🧙 Pattern Matching Avançado — Reconhecendo Padrões

## Revisão: pattern matching básico

```csharp
// Type pattern
if (entidade is Heroi heroi) { Console.WriteLine(heroi.Nome); }

// Switch expression com type pattern
string descricao = entidade switch
{
    Heroi h   => $"Herói: {h.Nome}",
    Inimigo i => $"Inimigo: {i.Nome} (XP: {i.XpRecompensa})",
    _         => "Entidade desconhecida"
};
```

---

## Property Pattern — Testando propriedades

```csharp
record Heroi(string Nome, string Classe, int Nivel, int Hp);

string GetBonus(Heroi heroi) => heroi switch
{
    { Classe: "Guerreiro", Nivel: >= 10 }   => "⚔️  +20% de dano físico",
    { Classe: "Maga",      Nivel: >= 10 }   => "✨ +30% de dano mágico",
    { Classe: "Guerreiro" }                  => "🛡️  +10% de defesa",
    { Hp: <= 20 }                            => "❤️‍🔥 Modo berserk ativado!",
    _                                        => "Nenhum bônus"
};

// Propriedades aninhadas
record Inventario(int Slots, bool TemEspada);
record Personagem(string Nome, Inventario Inv);

string GetDica(Personagem p) => p switch
{
    { Inv: { TemEspada: false } } => "Você deveria comprar uma espada!",
    { Inv: { Slots: 0 } }        => "Inventário cheio!",
    _                             => "Tudo certo"
};
```

---

## Positional Pattern — Desestruturando

```csharp
record Posicao(int X, int Y);

// Positional pattern: desestrutura o record
string DescreverPosicao(Posicao p) => p switch
{
    (0, 0)     => "Origem — ponto de partida",
    (0, _)     => "No eixo Y",
    (_, 0)     => "No eixo X",
    (> 0, > 0) => "Quadrante I — zona segura",
    (< 0, _)   => "Zona de perigo à esquerda",
    _           => "Posição desconhecida"
};

// Com tuplas
string AvaliarBatalha(int hp, int mana) => (hp, mana) switch
{
    (0, _)       => "💀 Morreu",
    (_, 0)       => "⚡ Sem mana",
    (< 20, _)    => "🩸 HP crítico",
    (_, < 10)    => "💧 Mana baixa",
    (>= 80, _)   => "💪 Ótima forma",
    _            => "👍 Estado normal"
};
```

---

## List Pattern (C# 11) — Testando listas e arrays

```csharp
string AnalisarInventario(List<string> inventario) => inventario switch
{
    []                          => "Inventário vazio!",
    [var unico]                 => $"Só tem: {unico}",
    [var primeiro, ..]          => $"Primeiro item: {primeiro}",
    [_, var segundo, ..]        => $"Segundo item: {segundo}",
    [.., var ultimo]            => $"Último item: {ultimo}",
    ["Espada", "Escudo", ..]    => "Guerreiro equipado!",
};

// Pattern com comprimento específico
bool EhParDePokemon(string[] time) => time is [_, _]; // exatamente 2 elementos

string AnalisarTime(string[] herois) => herois switch
{
    []              => "Sem heróis",
    [var h1]        => $"Solo: {h1}",
    [var h1, var h2] => $"Dupla: {h1} e {h2}",
    [var h1, .., var ultimo] => $"Time de {herois.Length}: {h1} ... {ultimo}",
};
```

---

## `when` guards — Condições extras

```csharp
string ClassificarInimigo(Inimigo inimigo) => inimigo switch
{
    var i when i.Nivel > 30 && i.Tipo == "Dragão"  => "🐉 Dragão Ancião!",
    var i when i.Hp > 1000                          => "💪 Elite Boss",
    Inimigo { Nivel: > 20 }                         => "⚠️  Inimigo poderoso",
    var i when i.Nivel < 5                          => "😊 Fácil",
    _                                               => "Normal"
};
```

---

## Combinando padrões: `and`, `or`, `not`

```csharp
bool EhNivelMedio(int nivel)  => nivel is >= 10 and <= 20;
bool EhExtremo(int nivel)     => nivel is < 5 or > 25;
bool NaoEhNovato(int nivel)   => nivel is not < 10;

// Em switch
string GetFaixa(int nivel) => nivel switch
{
    < 5                 => "Novato",
    >= 5 and < 15       => "Intermediário",
    >= 15 and < 25      => "Avançado",
    >= 25               => "Mestre",
};

// Com strings
bool EhMago(string classe) => classe is "Mago" or "Maga" or "Bruxo" or "Necromante";
```

---

## 🧪 Exercícios

1. Use property pattern para criar `GetDescricaoStatus(Heroi h)` baseado em HP% e nível
2. Use positional pattern com `(int x, int y)` para implementar movimento em mapa: `Mover(direcao)` → `(x+1, y)`, etc.
3. Use list pattern para analisar sequência de comandos `["norte", "norte", "leste"]` e descrever o caminho
4. **Desafio**: Implemente uma "máquina de estados" de batalha com switch expression usando pattern matching: (estado, input) → (novoEstado, acao)
