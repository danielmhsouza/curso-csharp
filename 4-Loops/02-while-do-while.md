# 🔄 While e Do-While — Loops Condicionais

## While — "Enquanto X, faça Y"

Use `while` quando **não sabe quantas vezes** o loop vai rodar — apenas sabe a condição de parada.

```csharp
// Loop principal do jogo — roda enquanto o herói estiver vivo
int hp = 100;

while (hp > 0)
{
    Console.WriteLine($"❤️  HP: {hp}");
    Console.WriteLine("1. Atacar  2. Curar  3. Fugir");
    Console.Write("Ação: ");
    string acao = Console.ReadLine()!;

    if (acao == "1")
        hp -= Random.Shared.Next(5, 15); // inimigo contra-ataca
    else if (acao == "2")
        hp = Math.Min(hp + 20, 100);
    else
        break; // fugiu — sai do while
}

if (hp <= 0)
    Console.WriteLine("💀 Game Over!");
else
    Console.WriteLine("💨 Você fugiu!");
```

---

## While com flag booleana (padrão comum)

```csharp
bool jogoAtivo = true;

while (jogoAtivo)
{
    Console.Clear();
    Console.WriteLine("=== MENU PRINCIPAL ===");
    Console.WriteLine("1. Nova Partida");
    Console.WriteLine("2. Continuar");
    Console.WriteLine("3. Configurações");
    Console.WriteLine("4. Sair");
    Console.Write("Opção: ");

    string opcao = Console.ReadLine()!;

    switch (opcao)
    {
        case "1": IniciarNovaPartida(); break;
        case "2": CarregarPartida(); break;
        case "3": AbrirConfiguracoes(); break;
        case "4": jogoAtivo = false; break; // encerra o loop
        default: Console.WriteLine("Opção inválida!"); break;
    }
}

Console.WriteLine("Até logo, aventureiro!");
```

---

## While para validação de input

```csharp
int nivel;
bool inputValido = false;

while (!inputValido)
{
    Console.Write("Digite seu nível (1-99): ");
    string entrada = Console.ReadLine()!;

    if (int.TryParse(entrada, out nivel) && nivel >= 1 && nivel <= 99)
    {
        inputValido = true;
        Console.WriteLine($"Nível {nivel} confirmado!");
    }
    else
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine("❌ Nível inválido! Digite um número entre 1 e 99.");
        Console.ResetColor();
    }
}
```

---

## Do-While — "Faça, depois verifique"

A diferença do `do-while`: o bloco executa **ao menos uma vez**, independente da condição.

```csharp
// Confirma antes de sair — garante que o jogador veja a pergunta
string resposta;

do
{
    Console.Write("Tem certeza que quer sair? (s/n): ");
    resposta = Console.ReadLine()!.ToLower();
}
while (resposta != "s" && resposta != "n");

if (resposta == "s")
    Console.WriteLine("Tchau!");
else
    Console.WriteLine("Continuando o jogo...");
```

---

## Quando usar cada um?

| Loop | Use quando... | Exemplo |
|------|--------------|---------|
| `for` | Sabe o número de iterações | Percorrer inventário de 10 slots |
| `while` | Condição conhecida, quantidade não | Loop principal do jogo |
| `do-while` | Precisa executar ao menos 1x | Validar input do usuário |

---

## Loop infinito com break controlado

```csharp
// Padrão "loop eterno com saída explícita"
while (true)
{
    Console.Write("Nome do herói (mínimo 3 chars): ");
    string nome = Console.ReadLine()!;

    if (nome.Length >= 3)
        break; // condição satisfeita, sai

    Console.WriteLine("❌ Nome muito curto!");
}
```

---

## Exemplo completo: Batalha por turnos com while

```csharp
int hpHeroi   = 100;
int hpGoblin  = 50;
int turno     = 1;

Console.WriteLine("=== BATALHA INICIADA: Herói vs Goblin ===\n");

while (hpHeroi > 0 && hpGoblin > 0)
{
    Console.WriteLine($"--- Turno {turno} ---");

    // Herói ataca
    int ataque = Random.Shared.Next(10, 25);
    hpGoblin -= ataque;
    Console.WriteLine($"⚔️  Herói atacou o Goblin: -{ataque} HP");

    // Verifica se o Goblin morreu
    if (hpGoblin <= 0)
        break;

    // Goblin contra-ataca
    int contraAtaque = Random.Shared.Next(5, 15);
    hpHeroi -= contraAtaque;
    Console.WriteLine($"👹 Goblin contra-atacou o Herói: -{contraAtaque} HP");

    Console.WriteLine($"HP: Herói={Math.Max(hpHeroi,0)} | Goblin={Math.Max(hpGoblin,0)}\n");
    turno++;
}

Console.WriteLine(hpGoblin <= 0
    ? $"🏆 Herói venceu em {turno} turnos! HP restante: {hpHeroi}"
    : $"💀 Herói foi derrotado no turno {turno}...");
```

---

## 🧪 Exercícios

1. Crie um "simulador de dungeon": enquanto o herói tiver HP, ele avança de sala em sala (com chance de encontrar monstro ou tesouro em cada sala)
2. Implemente validação completa para criar um personagem: nome (3-20 chars), nível (1-99), classe (G/M/A)
3. Crie um "jogo de adivinhar o número": o programa pensa em um número de 1-100 e o jogador tenta adivinhar com dicas (maior/menor)
4. **Desafio**: Implemente o jogo "Cara ou Coroa": o jogador aposta e o jogo continua até ele ficar sem fichas ou querer parar
