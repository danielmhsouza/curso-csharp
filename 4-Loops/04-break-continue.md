# 🛑 Break, Continue e Goto — Controlando o Fluxo

## `break` — Saindo do loop imediatamente

```csharp
// Procura o primeiro monstro no mapa
string[] mapa = { ".", ".", "M", ".", "T", "M", "." };

for (int i = 0; i < mapa.Length; i++)
{
    if (mapa[i] == "M")
    {
        Console.WriteLine($"🔴 Primeiro monstro encontrado na posição {i}!");
        break; // para o loop — não precisa verificar o restante
    }
    Console.WriteLine($"Posição {i}: seguro.");
}
```

### Break em switch dentro de loop

```csharp
bool emBatalha = true;

while (emBatalha)
{
    Console.Write("Ação (atacar/curar/fugir): ");
    string acao = Console.ReadLine()!;

    switch (acao)
    {
        case "atacar":
            Console.WriteLine("⚔️  Ataque!");
            break; // sai do switch (não do while!)
        case "curar":
            Console.WriteLine("💊 Curou!");
            break; // sai do switch
        case "fugir":
            Console.WriteLine("💨 Fugiu!");
            emBatalha = false; // isso vai encerrar o while
            break;
    }
}
```

---

## `continue` — Pula para a próxima iteração

```csharp
// Processa apenas inimigos vivos (HP > 0)
int[] hpsInimigos = { 50, 0, 30, 0, 80, 0, 15 };

for (int i = 0; i < hpsInimigos.Length; i++)
{
    if (hpsInimigos[i] <= 0)
    {
        Console.WriteLine($"Inimigo {i + 1}: já está morto, pulando...");
        continue; // pula para o próximo inimigo
    }

    // Só chega aqui se o inimigo estiver vivo
    Console.WriteLine($"Inimigo {i + 1}: atacando! HP={hpsInimigos[i]}");
}
```

### Continue para filtrar e processar

```csharp
var itensInventario = new List<(string nome, string tipo)>
{
    ("Espada de Ferro",  "Arma"),
    ("Poção de HP",      "Consumível"),
    ("Armadura de Couro","Armadura"),
    ("Poção de Mana",    "Consumível"),
    ("Escudo de Prata",  "Armadura"),
};

Console.WriteLine("=== Consumíveis ===");
foreach (var (nome, tipo) in itensInventario)
{
    if (tipo != "Consumível")
        continue; // pula se não for consumível

    Console.WriteLine($"  🧪 {nome}");
}
```

---

## Break em loops aninhados — Cuidado!

`break` sai apenas do **loop mais interno**:

```csharp
bool encontrou = false;

for (int linha = 0; linha < 5; linha++)
{
    for (int coluna = 0; coluna < 5; coluna++)
    {
        if (mapa[linha, coluna] == 'X')
        {
            Console.WriteLine($"Alvo em ({linha},{coluna})");
            encontrou = true;
            break; // sai apenas do loop de colunas!
        }
    }
    if (encontrou) break; // sai do loop de linhas
}
```

### Alternativa: usar método separado

```csharp
(int, int) EncontrarAlvo(char[,] mapa)
{
    for (int l = 0; l < mapa.GetLength(0); l++)
        for (int c = 0; c < mapa.GetLength(1); c++)
            if (mapa[l, c] == 'X')
                return (l, c); // return sai de todos os loops de uma vez!

    return (-1, -1); // não encontrado
}
```

---

## `goto` — Use com extrema moderação!

```csharp
// ⚠️ goto existe em C#, mas quase nunca é necessário
// O único uso razoável: sair de loops profundamente aninhados

for (int i = 0; i < 10; i++)
{
    for (int j = 0; j < 10; j++)
    {
        if (i == 3 && j == 5)
            goto Encontrado; // sai de ambos os loops
    }
}
Console.WriteLine("Não encontrado.");
goto Fim;

Encontrado:
Console.WriteLine("Encontrado em (3,5)!");

Fim:
Console.WriteLine("Busca concluída.");
```

> 💡 Na prática, prefira extrair o loop para um método e usar `return`. `goto` torna o código difícil de entender.

---

## Resumo visual

```
for/while/foreach
│
├── continue  →  pula para próxima iteração
│                ↩️ volta ao topo do loop
│
├── break     →  sai do loop atual
│                ⏩ continua após o loop
│
└── return    →  sai do método inteiro
                 🚪 inclui sair de qualquer loop
```

---

## 🧪 Exercícios

1. Crie um sistema de "varredura de dungeon": percorra uma grade 5x5 com `break` ao encontrar o tesouro
2. Filtre um inventário com `continue` para exibir apenas itens com valor > 100g
3. Implemente "busca de inimigo mais fraco": percorra uma lista e use `break` quando encontrar um com HP < 20
4. **Desafio**: Sem usar LINQ, implemente um loop que percorre uma lista de batalhas e para na primeira derrota do herói
