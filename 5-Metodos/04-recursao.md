# 🌀 Recursão — Dungeons dentro de Dungeons

## O que é recursão?

Recursão é quando um método **chama a si mesmo**. É como um dungeon dentro de um dungeon — você entra em uma sala que leva de volta para o início, mas em escala menor.

Toda recursão precisa de:
1. **Caso base** — a condição de parada (sem isso, loop infinito!)
2. **Chamada recursiva** — o método chamando a si mesmo com um problema menor

---

## Exemplo clássico: Contagem regressiva

```csharp
static void ContagemRegressiva(int n)
{
    // Caso base — condição de parada
    if (n <= 0)
    {
        Console.WriteLine("💥 BOOM!");
        return;
    }

    // Trabalho atual
    Console.WriteLine($"💣 {n}...");

    // Chamada recursiva (problema menor: n-1)
    ContagemRegressiva(n - 1);
}

ContagemRegressiva(5);
// 💣 5...
// 💣 4...
// 💣 3...
// 💣 2...
// 💣 1...
// 💥 BOOM!
```

---

## Fatorial — XP acumulado

```csharp
// Fatorial: n! = n * (n-1) * (n-2) * ... * 1
// Exemplo: XP para nível n = soma de todos os XPs anteriores
static long Fatorial(int n)
{
    if (n <= 1) return 1;           // caso base
    return n * Fatorial(n - 1);    // chamada recursiva
}

Console.WriteLine(Fatorial(5)); // 120 (5 * 4 * 3 * 2 * 1)
Console.WriteLine(Fatorial(10)); // 3628800
```

---

## Fibonacci — Sistema de level-up progressivo

```csharp
// XP necessário para cada nível segue Fibonacci: 1, 1, 2, 3, 5, 8, 13, 21...
static int XpParaNivel(int nivel)
{
    if (nivel <= 1) return 100;         // caso base: níveis 0 e 1
    if (nivel == 2) return 100;

    return XpParaNivel(nivel - 1) + XpParaNivel(nivel - 2); // recursão
}

// Exibir XP para os primeiros 10 níveis
for (int n = 1; n <= 10; n++)
    Console.WriteLine($"Nível {n:D2}: {XpParaNivel(n) * 100} XP");
```

> ⚠️ Fibonacci recursivo é ineficiente para números grandes — cada chamada recalcula tudo. Para produção, use a versão iterativa ou memoização.

---

## Percorrer estrutura em árvore — Dungeon com submasmorras

```csharp
class Sala
{
    public string Nome { get; set; } = "";
    public List<Sala> Saidas { get; set; } = new();
    public bool TemTesouro { get; set; }
}

// Busca recursiva: encontra todos os tesouros na dungeon
static void ExplorarSalas(Sala sala, int profundidade = 0)
{
    string indentacao = new string(' ', profundidade * 2);

    Console.Write($"{indentacao}🚪 {sala.Nome}");
    if (sala.TemTesouro) Console.Write(" 💎 TESOURO!");
    Console.WriteLine();

    // Recursão: explora cada saída
    foreach (Sala proxima in sala.Saidas)
        ExplorarSalas(proxima, profundidade + 1);
}
```

---

## Stack Overflow — O Inimigo da Recursão

```csharp
// ❌ Sem caso base = Stack Overflow (estoura a pilha de chamadas)
static void LoopInfinito(int n)
{
    Console.WriteLine(n);
    LoopInfinito(n + 1); // nunca para!
}
// System.StackOverflowException após ~10.000 chamadas
```

### Regra dos 3 passos para escrever recursão:

```
1. Defina o CASO BASE (quando parar)
2. Defina o PROGRESSO (cada chamada aproxima do caso base)
3. Escreva a CHAMADA RECURSIVA com problema menor
```

---

## Recursão vs Iteração

```csharp
// Potência — recursivo
static double PotenciaRec(double base_, int exp)
{
    if (exp == 0) return 1;
    return base_ * PotenciaRec(base_, exp - 1);
}

// Potência — iterativo (mais eficiente em memória)
static double PotenciaIter(double base_, int exp)
{
    double resultado = 1;
    for (int i = 0; i < exp; i++)
        resultado *= base_;
    return resultado;
}
```

**Quando usar recursão?**
- Problemas naturalmente recursivos (árvores, grafos, divisão e conquista)
- Código mais legível/elegante

**Quando preferir iteração?**
- Performance crítica
- Profundidade desconhecida (risco de stack overflow)

---

## 🧪 Exercícios

1. Crie uma função recursiva `SomaNivel(int nivel)` que retorna a soma de 1 até `nivel`
2. Implemente `Potencia(double base, int expoente)` recursivamente
3. Crie uma função `ContarItensNaDungeon(Sala salaInicial)` que percorre recursivamente uma árvore de salas
4. **Desafio**: Implemente o algoritmo de **Merge Sort** recursivo para ordenar um array de pontuações do ranking do jogo
