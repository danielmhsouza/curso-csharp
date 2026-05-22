# 📦 Variáveis — Guardando Informações do Jogo

## O que é uma variável?

Uma variável é um **espaço na memória** com um nome. Pensa nela como um **slot de inventário**: tem um nome, um tipo de item que aceita, e um valor guardado.

```csharp
// tipo    nome      valor
   int     vida   =  100;
   string  nome   =  "Arthas";
   bool    vivo   =  true;
```

---

## Declarando variáveis

```csharp
// Forma explícita (você define o tipo)
int vida = 100;
double ouro = 49.99;
string nomeHeroi = "Arthas";
bool estaVivo = true;
char classe = 'G'; // G de Guerreiro

// Forma com var (compilador infere o tipo)
var mana = 80;          // int
var velocidade = 1.5;   // double
var titulo = "Rei";     // string
```

> 💡 `var` não significa "sem tipo" — o tipo ainda é definido, só que o compilador descobre sozinho pelo valor atribuído. Você **não pode** mudar o tipo depois.

---

## Regras de nomenclatura

### ✅ Válido
```csharp
int hp = 100;
int hpMaximo = 100;        // camelCase — padrão para variáveis locais
int _nivel = 1;            // underscore permitido
int nivel2 = 1;            // número no final permitido
```

### ❌ Inválido
```csharp
int 2nivel = 1;            // não pode começar com número
int hp maximo = 100;       // não pode ter espaço
int class = "Mago";        // 'class' é palavra reservada do C#
```

### Convenções do C#

| Contexto | Convenção | Exemplo |
|----------|-----------|---------|
| Variável local | camelCase | `int vidaAtual` |
| Parâmetro | camelCase | `void Atacar(int dano)` |
| Campo privado | `_camelCase` | `private int _mana` |
| Propriedade pública | PascalCase | `public int MaxHp` |
| Constante | UPPER_CASE ou PascalCase | `const int MAX_NIVEL = 99` |

---

## Constantes

Valores que **nunca mudam** — como as regras do jogo:

```csharp
const int NIVEL_MAXIMO = 99;
const double TAXA_XP_BONUS = 1.5;
const string NOME_DO_JOGO = "Dungeon RPG";

// NIVEL_MAXIMO = 100; ← ERRO! Constantes não podem ser reatribuídas
```

---

## Múltiplas declarações

```csharp
// Declarar várias do mesmo tipo na mesma linha
int hp = 100, mana = 80, stamina = 60;

// Sem inicializar (cuidado — variáveis locais precisam de valor antes de usar)
int forca;
forca = 15; // atribuição posterior
```

---

## Exemplo: Ficha de personagem

```csharp
// Dados do personagem
string nomeHeroi = "Arthas";
int nivel = 1;
int hp = 100;
int hpMaximo = 100;
int mana = 80;
int manaMaxima = 80;
double ouro = 50.0;
bool estaVivo = true;
char classeChar = 'G'; // G=Guerreiro, M=Mago, A=Arqueiro

// Exibir ficha
Console.WriteLine($"=== {nomeHeroi} ===");
Console.WriteLine($"Nível: {nivel}");
Console.WriteLine($"HP:    {hp}/{hpMaximo}");
Console.WriteLine($"Mana:  {mana}/{manaMaxima}");
Console.WriteLine($"Ouro:  {ouro:F2}");  // F2 = 2 casas decimais
Console.WriteLine($"Vivo:  {estaVivo}");
```

---

## Escopo de variáveis

Uma variável só existe dentro do bloco `{}` onde foi declarada:

```csharp
int vida = 100; // existe em todo o programa (no top-level)

{
    int armadura = 25; // só existe aqui dentro
    Console.WriteLine(armadura); // OK
}

// Console.WriteLine(armadura); ← ERRO! armadura não existe aqui
Console.WriteLine(vida); // OK
```

---

## 🧪 Exercícios

1. Declare variáveis para representar um personagem completo (nome, classe, level, hp, mana, força, defesa, ouro)
2. Exiba a "ficha" do personagem formatada no console
3. Crie constantes para os valores máximos de HP e Mana
4. Experimente: o que acontece se você usar `var` e depois tentar atribuir um tipo diferente?

```csharp
var pontos = 100;
pontos = "cem"; // O que acontece?
```
