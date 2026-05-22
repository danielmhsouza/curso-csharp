# 📦 Arrays — O Inventário Fixo

## O que é um array?

Um array é uma **coleção de tamanho fixo** de elementos do mesmo tipo. Pensa nele como um inventário com **X slots predefinidos**.

```csharp
// Declaração e inicialização
string[] inventario = new string[5]; // 5 slots, todos null
int[] danos = { 15, 22, 8, 45, 30 }; // inicialização direta
```

---

## Acesso por índice (começa em 0!)

```csharp
string[] habilidades = { "Golpe", "Bloqueio", "Carga", "Grito de Guerra", "Escudo Sagrado" };
//                          [0]      [1]         [2]       [3]                [4]

Console.WriteLine(habilidades[0]);  // "Golpe"
Console.WriteLine(habilidades[4]);  // "Escudo Sagrado"

// Índices negativos (C# 8+ com ^ operator)
Console.WriteLine(habilidades[^1]); // último elemento: "Escudo Sagrado"
Console.WriteLine(habilidades[^2]); // penúltimo: "Grito de Guerra"
```

---

## Propriedades e métodos úteis

```csharp
int[] hps = { 50, 30, 80, 15, 65, 90, 22 };

Console.WriteLine(hps.Length);       // 7 — total de elementos
Console.WriteLine(hps.Min());        // 15 — menor valor
Console.WriteLine(hps.Max());        // 90 — maior valor
Console.WriteLine(hps.Sum());        // 352 — soma total
Console.WriteLine(hps.Average());    // 50.28... — média

Array.Sort(hps);                     // ordena: { 15, 22, 30, 50, 65, 80, 90 }
Array.Reverse(hps);                  // inverte: { 90, 80, 65, 50, 30, 22, 15 }

int indice = Array.IndexOf(hps, 65); // encontra índice do elemento 65
bool existe = Array.Exists(hps, x => x > 75); // existe algum > 75?
```

---

## Array bidimensional — Mapa do Dungeon

```csharp
// Declaração de array 2D
char[,] mapa = new char[5, 10];

// Inicialização com valores
char[,] miniMapa = {
    { '#','#','#','#','#','#','#','#' },
    { '#','.','.','.','M','.','T','#' },
    { '#','.','#','#','.','#','.','#' },
    { '#','@','.','.','.','.','.','#' },
    { '#','#','#','#','#','#','#','#' },
};

// Renderizar o mapa
for (int linha = 0; linha < miniMapa.GetLength(0); linha++)
{
    for (int col = 0; col < miniMapa.GetLength(1); col++)
    {
        char celula = miniMapa[linha, col];
        Console.ForegroundColor = celula switch
        {
            '@' => ConsoleColor.Yellow,  // herói
            'M' => ConsoleColor.Red,     // monstro
            'T' => ConsoleColor.Cyan,    // tesouro
            '#' => ConsoleColor.DarkGray,// parede
            _   => ConsoleColor.White    // vazio
        };
        Console.Write(celula + " ");
        Console.ResetColor();
    }
    Console.WriteLine();
}
```

---

## Array jagged (array de arrays)

```csharp
// Cada linha pode ter comprimento diferente
int[][] habilidadesPorClasse = new int[3][];
habilidadesPorClasse[0] = new int[] { 10, 15, 20 };       // Guerreiro: 3 habilidades
habilidadesPorClasse[1] = new int[] { 5, 8, 12, 18, 25 }; // Mago: 5 habilidades
habilidadesPorClasse[2] = new int[] { 8, 12, 16 };        // Arqueiro: 3 habilidades

foreach (int[] habs in habilidadesPorClasse)
{
    Console.WriteLine(string.Join(", ", habs));
}
```

---

## Ranges — Fatias de array (C# 8+)

```csharp
string[] itens = { "Espada", "Escudo", "Poção", "Mapa", "Chave", "Amuleto" };

string[] tresItens   = itens[0..3];   // ["Espada", "Escudo", "Poção"]
string[] dosUltimos  = itens[^2..];   // ["Chave", "Amuleto"]
string[] doMeio      = itens[2..4];   // ["Poção", "Mapa"]
string[] tudo        = itens[..];     // cópia de todos

// Equivalente ao substring mas para arrays!
```

---

## Copiar arrays

```csharp
int[] original = { 10, 20, 30, 40, 50 };

// ❌ Isso NÃO copia — ambas as variáveis apontam para o mesmo array!
int[] referencia = original;
referencia[0] = 999;
Console.WriteLine(original[0]); // 999! O original foi modificado

// ✅ Cópia real
int[] copia = (int[])original.Clone();
int[] copia2 = new int[original.Length];
Array.Copy(original, copia2, original.Length);
```

---

## 🧪 Exercícios

1. Crie um array de 8 monstros, ordene por nome e exiba numerado
2. Dado um array de HPs `{ 0, 45, 0, 80, 0, 30, 0 }`, conte quantos monstros ainda estão vivos
3. Crie um mapa 8x8 com `#` nas bordas e `.` no centro, depois coloque um `@` no centro e um `T` em posição aleatória
4. **Desafio**: Implemente Bubble Sort manualmente para ordenar um array de pontuações sem usar `Array.Sort`
