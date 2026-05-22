# 🔂 Sobrecarga de Métodos — Mesma Habilidade, Múltiplas Formas

## O que é Overloading?

Sobrecarga é definir **múltiplos métodos com o mesmo nome**, mas com **parâmetros diferentes**. O compilador escolhe automaticamente qual usar.

É como uma habilidade que tem versões fracas e fortes no mesmo botão:

```csharp
// Atacar sem parâmetros — ataque padrão
static int Atacar() => Random.Shared.Next(10, 20);

// Atacar com alvo específico
static int Atacar(string tipoInimigo) => tipoInimigo switch
{
    "Undead" => Random.Shared.Next(15, 30), // bônus contra mortos-vivos
    _        => Random.Shared.Next(10, 20)
};

// Atacar com ataque e defesa calculados
static int Atacar(int forca, int defesaInimigo)
    => Math.Max(1, forca * 2 - defesaInimigo + Random.Shared.Next(-3, 4));

// Atacar como crítico explícito
static int Atacar(int forca, int defesaInimigo, bool forcarCritico)
{
    int danoBase = Math.Max(1, forca * 2 - defesaInimigo);
    return forcarCritico ? danoBase * 2 : danoBase;
}
```

```csharp
// O compilador escolhe automaticamente!
int d1 = Atacar();                           // versão sem parâmetros
int d2 = Atacar("Undead");                   // versão com tipo
int d3 = Atacar(15, 8);                      // versão com forca/defesa
int d4 = Atacar(15, 8, forcarCritico: true); // versão com crítico
```

---

## Regras de sobrecarga

O compilador distingue sobrecargas por:
- Número de parâmetros
- Tipos dos parâmetros
- Ordem dos parâmetros

```csharp
// ✅ Overloads válidos
static void Curar(int quantidade) { }
static void Curar(double porcentagem) { }
static void Curar(int quantidade, string tipoPoção) { }

// ❌ Inválido — mesmo nome, mesmos tipos, só muda o nome do parâmetro
// static void Curar(int cura) { }      ← conflita com Curar(int quantidade)
```

---

## Overloading vs Parâmetros Opcionais

```csharp
// Opção 1: Sobrecarga (mais verbosa, mas mais flexível)
static void AtacarComEspada() { /* lógica padrão */ }
static void AtacarComEspada(int forcaBonus) { /* lógica com bonus */ }
static void AtacarComEspada(int forcaBonus, bool poisoned) { /* com veneno */ }

// Opção 2: Parâmetros opcionais (mais conciso)
static void AtacarComEspadaV2(int forcaBonus = 0, bool poisoned = false) { }

// Quando usar sobrecarga:
// - Quando as implementações diferem significativamente
// - Quando os parâmetros têm tipos diferentes
// Quando usar opcionais:
// - Quando é a mesma lógica com pequenas variações
```

---

## Exemplo: Sistema de mensagens de batalha

```csharp
// Overloads para exibir mensagens de diferentes contextos
static void LogBatalha(string mensagem)
    => Console.WriteLine($"[BATALHA] {mensagem}");

static void LogBatalha(string atacante, int dano)
    => Console.WriteLine($"[BATALHA] {atacante} causou {dano} de dano!");

static void LogBatalha(string atacante, int dano, bool critico)
{
    Console.ForegroundColor = critico ? ConsoleColor.Yellow : ConsoleColor.White;
    Console.WriteLine($"[BATALHA] {(critico ? "💥 CRÍTICO! " : "")}{atacante} causou {dano} de dano!");
    Console.ResetColor();
}

static void LogBatalha(string mensagem, ConsoleColor cor)
{
    Console.ForegroundColor = cor;
    Console.WriteLine($"[BATALHA] {mensagem}");
    Console.ResetColor();
}

// Uso natural:
LogBatalha("Batalha iniciada!");
LogBatalha("Arthas", 35);
LogBatalha("Jaina", 80, critico: true);
LogBatalha("Goblin derrotado!", ConsoleColor.Green);
```

---

## Overloading com tipos numéricos diferentes

```csharp
// Curar com valor fixo
static int Curar(int quantidade) => quantidade;

// Curar com porcentagem do HP máximo
static int Curar(double porcentagem, int hpMaximo)
    => (int)(hpMaximo * porcentagem);

// Curar com poção de tipo específico
static int Curar(string tipoPoção) => tipoPoção switch
{
    "Pequena"  => 30,
    "Média"    => 75,
    "Grande"   => 150,
    "Divina"   => int.MaxValue, // cura total
    _          => 0
};

int cura1 = Curar(50);                    // 50 HP fixo
int cura2 = Curar(0.25, 100);            // 25% de 100 HP = 25
int cura3 = Curar("Média");              // 75 HP
```

---

## 🧪 Exercícios

1. Crie sobrecargas para `ExibirPersonagem`: uma exibe apenas o nome, outra o nome e HP, outra a ficha completa
2. Sobrecarregue `CalcularDano` para aceitar: `(int forca)`, `(int forca, int defesa)`, `(int forca, int defesa, string elementoFraco)`
3. Crie sobrecargas de `AdicionarAoInventario`: para `string`, para `(string, int)` (item com quantidade), para `string[]` (múltiplos itens)
4. **Desafio**: Implemente um sistema de `Conjurar` com 4 sobrecargas (sem mana, com mana, com alvo, com alvo e potência)
