# ScopeGuard — Prompt para Claude Code
> Documento completo de implementação

---

## Visão Geral

ScopeGuard é uma ferramenta para freelancers registrarem o escopo inicial de projetos e documentarem cada alteração solicitada pelo cliente ao longo do tempo. Gera um histórico fidedigno de evidências com datas, valores, status de pagamento e comprovantes anexados — proteção contra scope creep e disputas futuras.

---

## Stack

- **Arquivo único:** `index.html` com HTML + CSS + Vanilla JS embutidos
- **Zero dependências externas**
- **Persistência:** `localStorage` para todos os dados
- **Comprovantes:** imagens JPG/PNG salvas em base64 dentro do localStorage
- **Exportação:** HTML gerado dinamicamente, impresso como PDF via `window.print()`

---

## Identidade Visual — Sistema SeVira

```css
:root {
  --verde: #1B4332;
  --verde-medio: #2D6A4F;
  --verde-claro: #40916C;
  --dourado: #D4A017;
  --dourado-claro: #F4C430;
  --fundo: #FFFFFF;
  --fundo-alt: #F8F9FA;
  --texto: #1F2937;
  --texto-suave: #6B7280;
  --borda: #E5E7EB;
  --sucesso: #10B981;
  --alerta: #F59E0B;
  --erro: #EF4444;
  --sombra: 0 1px 4px rgba(0,0,0,.08);
  --radius: 12px;
}
```

- Header com logo SeVira + título "ScopeGuard — Proteção de Escopo"
- Botão primário: fundo `--verde`, texto branco
- Destaque de valores pendentes: `--alerta`
- Destaque de valores pagos: `--sucesso`
- Destaque de alterações recusadas: `--erro`

---

## Estrutura de Dados (localStorage)

```javascript
const STORAGE_KEY = 'scopeguard_data'

// Estrutura completa
{
  projetos: [
    {
      id: "uuid",
      nome: "Site institucional XYZ",
      cliente: "João Silva",
      valorTotal: 5000,
      prazo: "2026-05-15",
      escopo: "Texto livre descrevendo tudo que está incluído no projeto...",
      criadoEm: "2026-04-04T00:00:00.000Z",
      status: "ativo", // ativo | concluido | cancelado
      alteracoes: [
        {
          id: "uuid",
          data: "2026-04-10T00:00:00.000Z",
          descricao: "Cliente pediu página extra de blog com sistema de categorias",
          status: "cobrado", // gratuito | cobrado | recusado
          complexidade: "media", // baixa | media | alta — só se status === 'cobrado'
          valor: 800, // só se status === 'cobrado'
          pagamento: "pendente", // pendente | pago — só se status === 'cobrado'
          comprovante: null // base64 da imagem ou null
        }
      ]
    }
  ]
}
```

---

## Telas e Fluxo

### Tela 1 — Lista de Projetos

Exibe todos os projetos cadastrados em cards com:
- Nome do projeto
- Nome do cliente
- Prazo formatado (ex: "15 mai 2026")
- Badge de status: `ativo` / `concluído` / `cancelado`
- Resumo rápido: "3 alterações · R$ 800 pendente"
  - Se não houver pendências: "3 alterações · tudo pago ✓"
  - Se não houver alterações: "Sem alterações"
- Botão "Abrir projeto"

Ações na tela:
- Botão "+ Novo Projeto" (abre modal de criação)
- Busca por nome de projeto ou cliente

---

### Tela 2 — Projeto Aberto

Dividida em duas seções:

#### Seção A — Escopo Original
Card com:
- Nome do projeto (grande, em destaque)
- Cliente, valor total, prazo
- Texto do escopo original em área de leitura (fundo levemente diferente, borda verde)
- Botão "Editar escopo" — abre modal de edição com confirmação ("Editar o escopo original é uma ação séria. Confirmar?")
- Data de criação do projeto

#### Seção B — Histórico de Alterações
Lista cronológica de todas as alterações registradas, da mais recente para a mais antiga.

Cada alteração exibe:
- Data formatada (ex: "10 abr 2026, 14:32")
- Descrição da alteração
- Badge de status colorido:
  - 🟢 `Incluído grátis`
  - 🟡 `Cobrado à parte`
  - 🔴 `Recusado`
- Se cobrado:
  - Complexidade: `Baixa` / `Média` / `Alta`
  - Valor: R$ X,XX
  - Status de pagamento: `Pendente` ou `Pago ✓`
  - Se pendente: botão "Marcar como pago"
  - Se pago: miniatura do comprovante (clicável para ampliar) ou "Sem comprovante"
- Botão de excluir alteração (com confirmação)

Ações na seção:
- Botão "+ Registrar Alteração" (abre modal)
- Botão "Exportar Evidências" (gera HTML/PDF)
- Botão "Arquivar Projeto" (muda status para concluído/cancelado)

---

### Modal — Novo Projeto

Campos:
```
Nome do projeto*       [input texto]
Cliente*               [input texto]
Valor total (R$)       [input moeda]
Prazo                  [input date]
Escopo do projeto*     [textarea grande — mínimo 4 linhas]
```

Botões: `Cancelar` | `Criar Projeto`

---

### Modal — Registrar Alteração

```
Data*                  [input datetime-local — pré-preenchido com agora]
Descrição*             [textarea — o que o cliente pediu]

Status*                [radio ou select]
  ○ Incluído grátis
  ○ Cobrado à parte
  ○ Recusado

--- aparece só se "Cobrado à parte" ---
Complexidade*          [select: Baixa | Média | Alta]
Valor cobrado (R$)*    [input moeda]
Status do pagamento*   [radio: Pendente | Pago]

--- aparece só se "Pago" ---
Comprovante            [input file — aceita JPG/PNG]
                       [preview da imagem antes de salvar]
```

Botões: `Cancelar` | `Salvar Alteração`

---

### Modal — Marcar como Pago

Abre quando clica em "Marcar como pago" numa alteração pendente:

```
Confirmar pagamento

Alteração: [descrição truncada]
Valor: R$ X,XX

Comprovante (opcional)   [input file — JPG/PNG]
                         [preview]
```

Botões: `Cancelar` | `Confirmar Pagamento`

---

### Modal — Visualizar Comprovante

Abre ao clicar na miniatura do comprovante. Exibe a imagem em tamanho maior com botão de fechar.

---

## Exportação HTML — Relatório de Evidências

Gerado ao clicar em "Exportar Evidências". Abre nova aba com HTML completo para impressão/PDF.

**Estrutura do relatório:**

```
HEADER
  Logo SeVira + "ScopeGuard — Relatório de Evidências"
  Data de geração

DADOS DO PROJETO
  Nome, Cliente, Valor total, Prazo, Status

ESCOPO ORIGINAL
  Texto completo do escopo
  Data de definição

RESUMO DE ALTERAÇÕES
  Total de alterações: X
  Incluídas grátis: X
  Cobradas à parte: X (total: R$ X,XX)
  Recusadas: X
  Valor pago: R$ X,XX
  Valor pendente: R$ X,XX

HISTÓRICO COMPLETO DE ALTERAÇÕES
  Para cada alteração (ordem cronológica):
    Data e hora
    Descrição
    Status (badge colorido)
    Se cobrada: complexidade, valor, status de pagamento
    Se pago com comprovante: imagem do comprovante embutida

RODAPÉ
  Disclaimer: "Documento gerado pelo ScopeGuard para fins de registro e evidência."
  Data e hora de geração

BOTÃO IMPRIMIR (some no print)
  "🖨️ Imprimir / Salvar PDF"  →  window.print()
```

---

## Regras de Negócio

1. Um projeto só pode ter seu escopo editado uma vez — após a primeira edição, registrar automaticamente uma entrada no histórico: "Escopo original editado em [data]"
2. Alterações não podem ser editadas após salvas — apenas excluídas (com confirmação)
3. Comprovante de imagem: converter para base64 no momento do upload, salvar junto com a alteração no localStorage
4. Se o base64 da imagem for muito grande (>2MB original), exibir aviso: "Imagem muito grande. Comprime a imagem antes de anexar."
5. Ao excluir um projeto, exibir confirmação com o nome do projeto digitado pelo usuário (prevenção de exclusão acidental)

---

## Responsividade

- Mobile-first
- Lista de projetos: cards empilhados em mobile, grid 2 colunas em desktop
- Projeto aberto: seções empilhadas em mobile, side-by-side em desktop (escopo à esquerda, alterações à direita)
- Modais: fullscreen em mobile, centered dialog em desktop

---

## Persistência e Limites

- Todos os dados em `localStorage`
- localStorage tem limite de ~5MB por domínio — o gargalo são os comprovantes em base64
- Exibir no rodapé do app: "Armazenamento usado: X KB / ~5 MB"
- Se ultrapassar 4MB, exibir aviso amarelo: "Espaço quase cheio. Considere exportar e limpar projetos antigos."

---

## O que NÃO construir

- Autenticação ou contas
- Sync com nuvem
- Envio de relatório por email
- Assinatura digital
- Múltiplos usuários

---

*Documento gerado em 04/04/2026*
