# 🧩 Métodos — Habilidades Reutilizáveis

## O que é um método?

Um método é um bloco de código com um **nome**, que pode ser **chamado várias vezes**. Como uma habilidade do RPG: você aprende uma vez e usa quantas vezes quiser.

Sem métodos, você repetiria o mesmo código em todo lugar. Com métodos, você define uma vez e reutiliza.

---

## Anatomia de um método

```csharp
//  modificador  tipo retorno  nome      parâmetros
    static        int          Atacar   (int forca, int defesaInimigo)
{
    int dano = forca * 2 - defesaInimigo;
    return Math.Max(1, dano); // retorna o dano calculado (mínimo 1)
}
```

| Parte | Descrição |
|-------|-----------|
| `static` | Não precisa de instância para chamar |
| `int` | Tipo do valor retornado |
| `Atacar` | Nome do método (PascalCase) |
| `(int forca, ...)` | Parâmetros de entrada |
| `return` | O valor que o método devolve |

---

## Métodos que não retornam nada (`void`)

```csharp
static void ExibirStatus(string nome, int hp, int hpMax, int nivel)
{
    Console.WriteLine($"╔══════════════════════╗");
    Console.WriteLine($"║ {nome,-20} ║");
    Console.WriteLine($"║ HP: {hp}/{hpMax}         ║");
    Console.WriteLine($"║ Nível: {nivel,-14} ║");
    Console.WriteLine($"╚══════════════════════╝");
    // sem return (ou return; sem valor)
}

// Chamada
ExibirStatus("Arthas", 75, 100, 12);
```

---

## Chamando métodos

```csharp
// Métodos com retorno — use o valor retornado
int dano = Atacar(15, 8);
Console.WriteLine($"Causou {dano} de dano!");

// Pode usar diretamente em expressões
Console.WriteLine($"Dano crítico: {Atacar(15, 8) * 2}");

// Métodos void — chamados como instrução
ExibirStatus("Arthas", 75, 100, 12);
```

---

## Múltiplos métodos trabalhando juntos

```csharp
// Programa principal
string nome = "Arthas";
int hp = 100, forca = 20, defesa = 10;
int hpGoblin = 50, defesaGoblin = 5;

ExibirStatus(nome, hp, 100, 1);

Console.WriteLine("\n=== BATALHA ===");

// Turno do herói
int danoHeroi = CalcularDano(forca, defesaGoblin);
hpGoblin = AplicarDano(hpGoblin, danoHeroi);
Console.WriteLine($"⚔️  {nome} causou {danoHeroi} de dano! Goblin HP: {hpGoblin}");

// Turno do goblin
int danoGoblin = CalcularDano(8, defesa);
hp = AplicarDano(hp, danoGoblin);
Console.WriteLine($"👹 Goblin causou {danoGoblin} de dano! {nome} HP: {hp}");

// Métodos definidos abaixo
static int CalcularDano(int ataque, int defesaAlvo)
{
    int dano = ataque - defesaAlvo + Random.Shared.Next(-3, 4); // variação
    return Math.Max(1, dano);
}

static int AplicarDano(int hpAtual, int dano)
{
    return Math.Max(0, hpAtual - dano);
}
```

---

## Parâmetros opcionais (default values)

```csharp
static void CriarPersonagem(
    string nome,
    string classe  = "Guerreiro",   // opcional — tem default
    int nivel      = 1,             // opcional
    bool tutorial  = true)          // opcional
{
    Console.WriteLine($"Criando {nome} — {classe} Nível {nivel}");
    if (tutorial)
        Console.WriteLine("Iniciando tutorial...");
}

// Chamadas válidas:
CriarPersonagem("Arthas");                          // usa todos os defaults
CriarPersonagem("Jaina", "Maga");                   // sobrescreve classe
CriarPersonagem("Thrall", "Xamã", 10, false);       // sobrescreve todos
CriarPersonagem("Sylvanas", tutorial: false);       // named argument
```

---

## Retornando múltiplos valores com Tuple

```csharp
static (int danoFinal, bool foiCritico) CalcularAtaque(int ataque, int defesa)
{
    bool critico = Random.Shared.Next(1, 101) <= 20; // 20% de chance
    int dano = (ataque - defesa) * (critico ? 2 : 1);
    return (Math.Max(1, dano), critico);
}

// Chamada com desestruturação
var (dano, critico) = CalcularAtaque(20, 8);

if (critico)
    Console.WriteLine($"💥 CRÍTICO! {dano} de dano!");
else
    Console.WriteLine($"⚔️  {dano} de dano.");
```

---

## Boas práticas

```csharp
// ✅ Nome descritivo — diz o que faz
static int CalcularDanoCritico(int danoBase) => danoBase * 2;

// ✅ Método pequeno — faz UMA coisa
static bool EstaVivo(int hp) => hp > 0;
static bool PodeUsarMagia(int mana, int custoMagia) => mana >= custoMagia;

// ✅ Expression body — para métodos simples (=>) 
static string GetStatusHp(int hp) => hp switch
{
    > 75 => "Saudável",
    > 50 => "Bom",
    > 25 => "Baixo",
    _    => "Crítico"
};
```

---

## 🧪 Exercícios

1. Crie um método `ExibirInventario(string[] itens)` que lista os itens numerados
2. Crie um método `CalcularXpParaProximoNivel(int nivelAtual)` que retorna o XP necessário
3. Implemente um método `RolarDados(int qtdDados, int lados)` que retorna a soma dos resultados
4. **Desafio**: Crie um mini-sistema de batalha usando ao menos 5 métodos separados (calcular dano, aplicar cura, verificar fim de batalha, exibir status, executar turno)
