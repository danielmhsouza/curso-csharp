# 🎯 Parâmetros Avançados — ref, out e params

## Parâmetros por valor vs por referência

Por padrão, C# passa **cópias** de variáveis para métodos:

```csharp
static void TentarCurar(int hp)
{
    hp += 50; // modifica apenas a CÓPIA local
}

int hpHeroi = 40;
TentarCurar(hpHeroi);
Console.WriteLine(hpHeroi); // ainda 40! O método não mudou nada
```

---

## `ref` — Passando por referência

Com `ref`, o método recebe um **alias** para a variável original:

```csharp
static void Curar(ref int hp, int cura, int hpMax)
{
    hp = Math.Min(hp + cura, hpMax); // modifica o ORIGINAL
}

int hpHeroi = 40;
Curar(ref hpHeroi, 50, 100); // precisa de ref na chamada também
Console.WriteLine(hpHeroi); // 90! Funcionou!
```

```csharp
// Exemplo: swap de posições no mapa
static void TrocarPosicoes(ref int posX, ref int posY, int novoX, int novoY)
{
    posX = novoX;
    posY = novoY;
}

int x = 3, y = 7;
TrocarPosicoes(ref x, ref y, 5, 2);
Console.WriteLine($"Nova posição: ({x}, {y})"); // (5, 2)
```

---

## `out` — Retornando múltiplos valores sem tuple

`out` é como `ref`, mas a variável **não precisa ser inicializada** antes — o método DEVE atribuir um valor:

```csharp
static bool TentarParsearNivel(string entrada, out int nivel)
{
    if (int.TryParse(entrada, out nivel) && nivel >= 1 && nivel <= 99)
        return true;

    nivel = 1; // deve atribuir mesmo no caso de falha
    return false;
}

Console.Write("Nível (1-99): ");
string input = Console.ReadLine()!;

if (TentarParsearNivel(input, out int nivelFinal))
    Console.WriteLine($"Personagem criado no nível {nivelFinal}!");
else
    Console.WriteLine($"Entrada inválida, usando nível 1.");
```

---

## `params` — Número variável de argumentos

Permite passar qualquer quantidade de argumentos do mesmo tipo:

```csharp
static int SomarDanos(params int[] danos)
{
    int total = 0;
    foreach (int dano in danos)
        total += dano;
    return total;
}

// Pode chamar com qualquer quantidade de argumentos!
int d1 = SomarDanos(10);
int d2 = SomarDanos(10, 20, 30);
int d3 = SomarDanos(5, 15, 25, 35, 45); // quantos quiser!

// Também aceita um array
int[] danosTurno = { 12, 8, 22, 15 };
int d4 = SomarDanos(danosTurno);
```

---

## `in` — Passagem por referência somente leitura

Útil para structs grandes — evita cópia sem permitir modificação:

```csharp
struct DadosPersonagem
{
    public string Nome;
    public int Hp, Mana, Forca, Defesa, Nivel;
    // ... muitos campos
}

static void ExibirFicha(in DadosPersonagem dados) // passa ref, mas não permite modificar
{
    Console.WriteLine($"Nome: {dados.Nome}, HP: {dados.Hp}");
    // dados.Hp = 999; ← ERRO! 'in' é somente leitura
}
```

---

## Parâmetros nomeados (named arguments)

Permite passar argumentos fora de ordem pelo nome:

```csharp
static void CriarHeroi(string nome, int nivel = 1, string classe = "Guerreiro", bool tutorial = true)
{
    Console.WriteLine($"{nome} - {classe} Nível {nivel} (Tutorial: {tutorial})");
}

// Chamadas com named arguments — melhora a legibilidade!
CriarHeroi(nome: "Arthas", tutorial: false, classe: "Paladino");
CriarHeroi("Jaina", nivel: 10, classe: "Maga");
```

---

## Exemplo completo: Sistema de batalha com ref

```csharp
static void ExecutarBatalha(
    ref int hpHeroi,
    ref int hpInimigo,
    int ataqueHeroi,
    int ataqueInimigo)
{
    // Herói ataca primeiro
    int danoHeroi = CalcularDano(ataqueHeroi, 5);
    hpInimigo = Math.Max(0, hpInimigo - danoHeroi);
    Console.WriteLine($"Herói atacou: -{danoHeroi} HP no inimigo");

    if (hpInimigo == 0) return; // inimigo morreu, não contra-ataca

    // Inimigo contra-ataca
    int danoInimigo = CalcularDano(ataqueInimigo, 3);
    hpHeroi = Math.Max(0, hpHeroi - danoInimigo);
    Console.WriteLine($"Inimigo contra-atacou: -{danoInimigo} HP no herói");
}

static int CalcularDano(int ataque, int defesa)
    => Math.Max(1, ataque - defesa + Random.Shared.Next(-2, 3));

// Uso
int hpH = 100, hpI = 60;
ExecutarBatalha(ref hpH, ref hpI, 18, 12);
Console.WriteLine($"Após batalha — Herói: {hpH} | Inimigo: {hpI}");
```

---

## 🧪 Exercícios

1. Crie um método com `out` que retorna o nome, a classe e o nível de um personagem parsados de uma string como `"Arthas:Guerreiro:15"`
2. Use `params` para criar um método `LogBatalha(string prefixo, params string[] eventos)` que exibe cada evento formatado
3. Crie um método `AplicarEfeitos(ref int hp, ref int mana, params string[] efeitos)` que processa uma lista de efeitos (veneno, cura, regeneração)
4. **Desafio**: Implemente um método de troca de itens `TrocarEquipamento(ref string equipado, ref string mochila)` e demonstrate-o
