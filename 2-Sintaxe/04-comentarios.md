# 💬 Comentários — Documentando Sua Aventura

## Tipos de comentários em C#

Comentários são ignorados pelo compilador — servem para **explicar o código** para outras pessoas (ou para você mesmo no futuro).

### Linha única (`//`)

```csharp
int hp = 100;           // HP inicial do herói
int dano = 0;           // Dano calculado no turno

// Ataque básico
dano = forca * 2 - defesaInimigo;
```

### Múltiplas linhas (`/* */`)

```csharp
/*
 * Sistema de batalha por turnos
 * Cada turno: herói ataca, monstro ataca, aplica status effects
 * Batalha termina quando hp de um dos dois chega a 0
 */
void ExecutarTurno() { ... }
```

### Comentários de documentação XML (`///`)

Esses aparecem no IntelliSense da IDE — muito úteis em código que será reutilizado:

```csharp
/// <summary>
/// Calcula o dano de um ataque considerando crítico e defesa.
/// </summary>
/// <param name="ataque">Poder de ataque do atacante.</param>
/// <param name="defesa">Defesa do alvo.</param>
/// <param name="critico">Se é um ataque crítico (dano dobrado).</param>
/// <returns>O dano final causado (mínimo 1).</returns>
int CalcularDano(int ataque, int defesa, bool critico)
{
    int danoBase = ataque - defesa;
    if (critico) danoBase *= 2;
    return Math.Max(1, danoBase); // mínimo 1 de dano
}
```

---

## Boas práticas de comentários

### ✅ Comente o "porquê", não o "o quê"

```csharp
// ❌ Ruim — o código já diz isso
nivel = nivel + 1; // incrementa nível em 1

// ✅ Bom — explica a razão
nivel++; // Level up: o jogador acumulou XP suficiente para subir de nível
```

### ✅ Comente lógica não óbvia

```csharp
// A fórmula de dano usa raiz quadrada para escalar suavemente
// com o nível (evita one-shots em alto nível)
int dano = (int)(ataque * Math.Sqrt(nivel) / defesa);
```

### ❌ Evite comentários desatualizados

```csharp
// Multiplica o dano por 2
int dano = ataque * 3; // ← comentário desatualizado é pior que nenhum!
```

---

## TODO e FIXME

Comentários especiais que IDEs reconhecem:

```csharp
// TODO: Implementar sistema de magia
// FIXME: Bug — o personagem não morre quando hp chega a 0
// HACK: Solução temporária, precisa de refatoração
// NOTE: Esta fórmula foi copiada do design doc v2.3
```

---

## Desativando código temporariamente

```csharp
// Versão simples (temporariamente desativada)
// Console.WriteLine("Debug: HP = " + hp);

/* Bloco de debug desativado
Console.WriteLine($"=== DEBUG ===");
Console.WriteLine($"HP: {hp}");
Console.WriteLine($"Dano: {dano}");
Console.WriteLine($"=============");
*/

// Versão nova (ativa)
Console.WriteLine($"Status: HP {hp}/100");
```

> 💡 Em vez de comentar código desativado, use `#if DEBUG` para logs de debug que só aparecem em builds de desenvolvimento:

```csharp
#if DEBUG
    Console.WriteLine($"[DEBUG] HP={hp}, Dano={dano}");
#endif
```

---

## Regiões — Organizando arquivos grandes

```csharp
#region Configurações iniciais

const int HP_INICIAL = 100;
const int MANA_INICIAL = 80;
const int NIVEL_INICIAL = 1;

#endregion

#region Sistema de batalha

void Atacar() { ... }
void Defender() { ... }
void UsarMagia() { ... }

#endregion

#region Utilitários

void MostrarStatus() { ... }
void SalvarJogo() { ... }

#endregion
```

---

## 🧪 Exercícios

1. Adicione comentários XML (`///`) a um método `CalcularCura(int curaBase, int nivel)`
2. Escreva um bloco de comentário explicando a lógica de um sistema de level-up
3. Identifique no seu código atual onde um comentário seria útil e adicione-o
4. Crie uma seção com `#region` para organizar as diferentes partes do seu programa
