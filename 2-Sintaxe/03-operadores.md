# ⚡ Operadores — As Habilidades do Código

## Operadores Aritméticos

Os clássicos das batalhas matemáticas:

```csharp
int hp        = 100;
int dano      = 25;
int cura      = 15;
int multiplicador = 2;

int hpAposAtaque = hp - dano;         // 75  (subtração)
int hpAposCura   = hpAposAtaque + cura; // 90  (adição)
int danoCritico  = dano * multiplicador; // 50  (multiplicação)
int danoReduzido = dano / 2;           // 12  (divisão inteira!)
int resto        = dano % 3;           // 1   (módulo/resto)

// Divisão com double para resultado decimal
double danoExato = dano / 2.0;        // 12.5
```

> ⚠️ `25 / 2` em C# é `12`, não `12.5`! Divisão de inteiros trunca o resultado. Para decimais, use `25.0 / 2` ou `(double)25 / 2`.

---

## Operadores de Atribuição

```csharp
int hp = 100;

hp += 20;   // hp = hp + 20  → 120  (cura)
hp -= 30;   // hp = hp - 30  → 90   (dano)
hp *= 2;    // hp = hp * 2   → 180  (buff de HP dobrado)
hp /= 3;    // hp = hp / 3   → 60   (debuff)
hp %= 7;    // hp = hp % 7   → 4    (resto)
```

---

## Operadores de Incremento e Decremento

```csharp
int nivel = 1;

nivel++;  // nivel = nivel + 1 → 2 (level up!)
nivel--;  // nivel = nivel - 1 → 1

// Pré vs pós incremento
int a = 5;
int b = a++; // b = 5, a = 6 (pós: atribui PRIMEIRO, incrementa DEPOIS)
int c = ++a; // c = 7, a = 7 (pré: incrementa PRIMEIRO, atribui DEPOIS)
```

---

## Operadores de Comparação

Retornam sempre `bool` (`true` ou `false`):

```csharp
int hpHeroi  = 45;
int hpMonstro = 80;

bool heioTemMaisHp   = hpHeroi > hpMonstro;   // false
bool monstroTemMenos = hpHeroi < hpMonstro;   // true
bool igual           = hpHeroi == hpMonstro;  // false
bool diferente       = hpHeroi != hpMonstro;  // true
bool maisorIgual     = hpHeroi >= 45;         // true
bool menorIgual      = hpHeroi <= 50;         // true

// Strings: use == para comparar conteúdo
string classe = "Mago";
bool eMago = classe == "Mago"; // true
```

---

## Operadores Lógicos

Combinam condições para decisões mais complexas:

```csharp
int hp   = 45;
int mana = 90;
bool temArma = true;

// AND — ambas precisam ser true
bool podeAtacar = hp > 0 && temArma;       // true (tem hp E tem arma)

// OR — pelo menos uma precisa ser true
bool precisaCura = hp < 30 || mana < 20;  // false

// NOT — inverte
bool estaDebilitado = !podeAtacar;        // false

// Combinação real
bool podeUsarMagia = hp > 0 && mana >= 30 && classe == "Mago";
```

### Curto-circuito (short-circuit evaluation)

```csharp
// Se a primeira condição for false no &&, a segunda NÃO é avaliada
bool resultado = hp > 0 && AlgumMetodoLento(); // AlgumMetodoLento só roda se hp > 0

// Se a primeira for true no ||, a segunda NÃO é avaliada
bool resultado2 = hp > 50 || AlgumMetodoLento(); // AlgumMetodoLento só roda se hp <= 50
```

---

## Operador Ternário

O "if em linha" — para atribuições rápidas:

```csharp
// condição ? valor_se_true : valor_se_false
int hp = 45;

string statusHp = hp > 50 ? "Saudável" : "Em perigo";
// "Em perigo"

string cor = hp <= 20 ? "Vermelho" : hp <= 50 ? "Amarelo" : "Verde";
// "Amarelo" (ternário encadeado — use com moderação!)
```

---

## Operadores Bit a Bit

Usados em flags de status (muito comum em jogos!):

```csharp
// Status effects como flags de bits
const int ENVENENADO  = 0b0001; // 1
const int PARALISADO  = 0b0010; // 2
const int CONFUSO     = 0b0100; // 4
const int SILENCIADO  = 0b1000; // 8

int statusInimigo = ENVENENADO | CONFUSO; // 0101 = 5

// Verificar se tem um status
bool estaEnvenenado = (statusInimigo & ENVENENADO) != 0; // true
bool estaParalisado = (statusInimigo & PARALISADO) != 0; // false

// Adicionar status
statusInimigo |= PARALISADO; // adiciona paralisado

// Remover status
statusInimigo &= ~ENVENENADO; // remove envenenado
```

---

## Precedência de Operadores

Da maior para menor prioridade (como na matemática):

```
++, --          (incremento/decremento)
*, /, %         (multiplicação/divisão)
+, -            (adição/subtração)
<, >, <=, >=    (comparação)
==, !=          (igualdade)
&&              (AND lógico)
||              (OR lógico)
?:              (ternário)
=, +=, -=...    (atribuição)
```

```csharp
int resultado = 2 + 3 * 4;       // 14 (não 20!) — * tem precedência
int resultado2 = (2 + 3) * 4;    // 20 — parênteses forçam a ordem
```

---

## 🧪 Exercícios

1. Calcule o dano de um ataque crítico: `danoBase * 2.5 - defesaInimigo`
2. Verifique se um personagem pode entrar em uma dungeon: nível >= 10 **E** tem equipe **E** não está envenenado
3. Crie um sistema de flags de status usando operadores bit a bit
4. Use o operador ternário para decidir se o personagem subiu de nível (xp >= 100)
