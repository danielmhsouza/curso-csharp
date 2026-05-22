# 🗃️ Outras Coleções — Stack, Queue, HashSet

## Além de List e Dictionary

O .NET tem coleções especializadas para diferentes comportamentos. Escolher a certa pode simplificar muito o código.

---

## Stack<T> — Pilha de Feitiços (LIFO)

**LIFO**: Last In, First Out. O último elemento adicionado é o primeiro removido. Como uma pilha de pratos — você pega de cima.

**Em jogos**: histórico de ações (Ctrl+Z), pilha de estados (menus), histórico de combate.

```csharp
var pilhaDeacoes = new Stack<string>();

// Push — empilha (adiciona no topo)
pilhaDeacoes.Push("Mover para o Norte");
pilhaDeacoes.Push("Atacar Goblin");
pilhaDeacoes.Push("Usar Poção");
pilhaDeacoes.Push("Abrir Baú");

Console.WriteLine($"Ações na pilha: {pilhaDeacoes.Count}"); // 4

// Peek — olha o topo SEM remover
Console.WriteLine($"Última ação: {pilhaDeacoes.Peek()}"); // "Abrir Baú"

// Pop — remove do topo (Ctrl+Z!)
string undoAcao = pilhaDeacoes.Pop();
Console.WriteLine($"Desfazendo: {undoAcao}"); // "Abrir Baú"
Console.WriteLine($"Ações restantes: {pilhaDeacoes.Count}"); // 3

// Iterar (sem remover)
foreach (string acao in pilhaDeacoes)
    Console.WriteLine($"  → {acao}");
// Sai em ordem inversa ao de entrada: "Usar Poção", "Atacar Goblin", "Mover..."
```

### Stack para gerenciar estados do jogo (state machine)

```csharp
var estadosDoJogo = new Stack<string>();

void EntrarEmMenu(string menu)
{
    estadosDoJogo.Push(menu);
    Console.WriteLine($"Entrando em: {menu}");
}

void Voltar()
{
    if (estadosDoJogo.Count > 1)
    {
        string atual = estadosDoJogo.Pop();
        Console.WriteLine($"Saindo de: {atual} → {estadosDoJogo.Peek()}");
    }
}

EntrarEmMenu("MenuPrincipal");
EntrarEmMenu("Inventário");
EntrarEmMenu("Detalhes do Item");
Voltar(); // volta ao Inventário
Voltar(); // volta ao MenuPrincipal
```

---

## Queue<T> — Fila de Inimigos (FIFO)

**FIFO**: First In, First Out. O primeiro adicionado é o primeiro removido. Como uma fila de banco.

**Em jogos**: fila de inimigos para spawnar, fila de ações de AI, processar eventos em ordem.

```csharp
var filaDeSpawn = new Queue<string>();

// Enqueue — entra no fim da fila
filaDeSpawn.Enqueue("Goblin");
filaDeSpawn.Enqueue("Goblin Arqueiro");
filaDeSpawn.Enqueue("Orc");
filaDeSpawn.Enqueue("Troll");
filaDeSpawn.Enqueue("Boss: Dragão");

Console.WriteLine($"Inimigos na fila: {filaDeSpawn.Count}");

// Peek — olha o próximo SEM remover
Console.WriteLine($"Próximo inimigo: {filaDeSpawn.Peek()}"); // "Goblin"

// Dequeue — remove do início (spawna o inimigo)
int turno = 1;
while (filaDeSpawn.Count > 0)
{
    string inimigo = filaDeSpawn.Dequeue();
    Console.WriteLine($"Turno {turno++}: 👹 {inimigo} entrou na batalha!");
}
```

---

## HashSet<T> — Habilidades Únicas

Um HashSet garante que **não há duplicatas**. Todas as operações são O(1). Perfeito para verificar pertencimento.

**Em jogos**: achievements desbloqueados, áreas visitadas, status effects ativos, receitas conhecidas.

```csharp
var achievementsDesbloqueados = new HashSet<string>();

// Add — adiciona (retorna false se já existe)
achievementsDesbloqueados.Add("Primeira Vitória");
achievementsDesbloqueados.Add("Sobreviveu com 1 HP");
bool adicionou = achievementsDesbloqueados.Add("Primeira Vitória"); // false!

Console.WriteLine($"Conquistado: {adicionou}"); // False
Console.WriteLine($"Total achievements: {achievementsDesbloqueados.Count}"); // 2

// Contains — verificação O(1)
bool temAchievement = achievementsDesbloqueados.Contains("Primeira Vitória"); // true

// Remove
achievementsDesbloqueados.Remove("Sobreviveu com 1 HP");
```

### Operações de conjuntos

```csharp
var habilidadesGuerreiro = new HashSet<string> { "Golpe", "Bloqueio", "Carga" };
var habilidadesPaladino  = new HashSet<string> { "Golpe", "Sagrado", "Cura", "Bloqueio" };

// Intersect — habilidades em COMUM
var emComum = habilidadesGuerreiro.Intersect(habilidadesPaladino);
Console.WriteLine("Em comum: " + string.Join(", ", emComum));
// "Golpe, Bloqueio"

// Union — todas as habilidades (sem duplicata)
var todas = habilidadesGuerreiro.Union(habilidadesPaladino);
Console.WriteLine("Todas: " + string.Join(", ", todas));

// Except — só no Guerreiro, não no Paladino
var exclusivaGuerreiro = habilidadesGuerreiro.Except(habilidadesPaladino);
Console.WriteLine("Exclusivas Guerreiro: " + string.Join(", ", exclusivaGuerreiro));
// "Carga"
```

---

## Comparativo rápido

| Coleção | Acesso | Inserção | Remoção | Ordenada | Duplicatas |
|---------|--------|----------|---------|----------|------------|
| `List<T>` | O(1) índice | O(1) fim | O(n) meio | Sim | Sim |
| `Dictionary<K,V>` | O(1) chave | O(1) | O(1) | Não | Não (chave) |
| `Stack<T>` | Topo O(1) | O(1) topo | O(1) topo | Não | Sim |
| `Queue<T>` | Frente O(1) | O(1) fim | O(1) frente | Não | Sim |
| `HashSet<T>` | O(1) | O(1) | O(1) | Não | Não |

---

## 🧪 Exercícios

1. Use `Stack` para implementar um sistema de "Ctrl+Z" com histórico de movimentos do personagem
2. Use `Queue` para simular ondas de inimigos em um tower defense: 3 goblins, 2 orcs, 1 troll, 1 boss
3. Use `HashSet` para rastrear salas visitadas em um dungeon e avisar quando o jogador entrar em uma já conhecida
4. **Desafio**: Combine as três: use `Queue` para a fila de ações do jogador, `Stack` para desfazer, e `HashSet` para habilidades já aprendidas
