# 🔁 For Loop — Repetindo Ações no Dungeon

## O que é um loop?

Um loop executa um bloco de código **repetidamente** enquanto uma condição for verdadeira. Em jogos, usamos loops para: turnos de batalha, percorrer inventários, animar barras de HP, renderizar mapas.

---

## Anatomia do `for`

```csharp
//     início   condição    incremento
for (int i = 0; i < 10;     i++)
{
    // executa enquanto i < 10
    Console.WriteLine($"Turno {i + 1}");
}
```

| Parte | Quando executa |
|-------|----------------|
| `int i = 0` | Uma vez, antes de tudo |
| `i < 10` | Antes de cada iteração (para quando false) |
| `i++` | Depois de cada iteração |

---

## Exemplos com jogos

### Barra de HP animada

```csharp
int hpAtual  = 100;
int hpFinal  = 30;
int passos   = 10;
int reducao  = (hpAtual - hpFinal) / passos;

Console.WriteLine("Herói tomou dano!\n");

for (int i = 0; i < passos; i++)
{
    hpAtual -= reducao;
    int barras = hpAtual / 10;
    string barra = new string('█', barras) + new string('░', 10 - barras);
    Console.Write($"\rHP: [{barra}] {hpAtual}/100 ");
    Thread.Sleep(100); // pausa visual
}
Console.WriteLine();
```

### Simulando turnos de batalha

```csharp
int hpHeroi   = 100;
int hpInimigo = 80;
int turno     = 1;

for (int t = 1; t <= 10 && hpHeroi > 0 && hpInimigo > 0; t++)
{
    int danoHeroi   = Random.Shared.Next(10, 25);
    int danoInimigo = Random.Shared.Next(8, 20);

    hpInimigo -= danoHeroi;
    hpHeroi   -= danoInimigo;

    Console.WriteLine($"Turno {t}: Herói causou {danoHeroi} | Inimigo causou {danoInimigo}");
    Console.WriteLine($"         HP Herói: {Math.Max(hpHeroi, 0)} | HP Inimigo: {Math.Max(hpInimigo, 0)}\n");
}
```

### Percorrendo um array de inimigos

```csharp
string[] inimigos = { "Goblin", "Orc", "Troll", "Dragão" };

for (int i = 0; i < inimigos.Length; i++)
{
    Console.WriteLine($"[{i + 1}] {inimigos[i]}");
}
```

---

## Loop reverso

```csharp
// Countdown para explosão de bomba
for (int i = 5; i >= 1; i--)
{
    Console.WriteLine($"💣 {i}...");
    Thread.Sleep(500);
}
Console.WriteLine("💥 BOOM!");
```

---

## Loop com passo diferente

```csharp
// Monstros surgem em ondas de 5 em 5
for (int onda = 5; onda <= 50; onda += 5)
{
    Console.WriteLine($"⚔️  Onda de {onda} monstros chegando!");
}

// Contar de trás pra frente de 2 em 2
for (int i = 10; i >= 0; i -= 2)
{
    Console.Write($"{i} ");
}
// 10 8 6 4 2 0
```

---

## Loop aninhado (nested) — Renderizando um mapa

```csharp
int linhas  = 5;
int colunas = 10;
Random rng  = new Random(42); // seed fixa para reproduzir

for (int linha = 0; linha < linhas; linha++)
{
    for (int coluna = 0; coluna < colunas; coluna++)
    {
        int tipo = rng.Next(1, 11); // 1 a 10
        char celula = tipo switch
        {
            1     => 'M',   // 10% monstro
            2     => 'T',   // 10% tesouro
            _     => '.'    // 80% vazio
        };
        Console.Write(celula + " ");
    }
    Console.WriteLine();
}
```

**Saída esperada:**
```
. . . T . . . . . M
. M . . . . T . . .
. . . . M . . . . .
T . . . . . . M . .
. . T . . . . . . .
```

---

## `break` e `continue` dentro do for

```csharp
// break — sai do loop imediatamente
for (int i = 1; i <= 100; i++)
{
    if (i == 5)
    {
        Console.WriteLine("Inimigo derrotado na posição 5! Parando busca.");
        break; // sai do loop
    }
    Console.WriteLine($"Verificando posição {i}...");
}

// continue — pula para a próxima iteração
for (int i = 1; i <= 10; i++)
{
    if (i % 2 == 0) continue; // pula números pares

    Console.WriteLine($"Turno ímpar: {i}");
}
```

---

## 🧪 Exercícios

1. Simule 5 turnos de batalha: a cada turno, herói e monstro causam dano aleatório e exiba os HPs
2. Renderize uma tabela de multiplicação do dano (1x a 10x) para um dano base de 15
3. Encontre o item mais poderoso em um array de danos: `{15, 42, 7, 88, 23, 55}`
4. **Desafio**: Gere um labirinto 8x8 com paredes (`#`) e caminhos (`.`) usando loops aninhados e Random
