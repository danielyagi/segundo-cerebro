# Pierre Finance — Descoberta da Rota REST Correta (28/11/2026)

## Contexto

O usuário Daniel Yagi utiliza Pierre Finance (Open Finance Brasil) no **plano gratuito (Básico)**.
Estava com erro `no_subscription` ao tentar conectar via **MCP** (`https://pierre.finance/mcp`).
Precisava da rota REST correta para consumir dados do Itaú.

## Descoberta Principal

### ❌ Rotas ERRADAS (retornam 404)
- `/api/accounts`
- `/tools/api/accounts`

### ✅ Rota CORRETA
- `https://pierre.finance/tools/api/<operationId>`
- OperationId usa **hífen** (snake_case/kebab-case), **não** camelCase
- Exemplo: `GET /tools/api/get-accounts` → retorna 200 com dados reais

### Plano Gratuito (Básico) — Status Verificado
| Interface | Funciona? |
|-----------|-----------|
| **API REST** | ✅ **SIM** — confirmado na prática com chave válida |
| **MCP** | ❌ **NÃO** — retorna `401 no_subscription` |

Fonte: [Centro de Ajuda Pierre](https://ajuda.pierre.finance/pt-BR/articles/17694936-...)
diz "API funciona em qualquer plano, inclusive no Básico".
Docs de dev (docs.pierre.finance) dizem "requer assinatura ativa" para endpoints de dados.
A prática no Básico = **REST funciona**.

## 8 Endpoints REST Reais (GET, exceto manual-update=POST)

1. `get-accounts` — lista contas e IDs
2. `get-balance` — liquidez consolidada
3. `get-balance-by-account` — saldo por conta
4. `get-transactions` — transações com filtros (startDate, endDate, categories, format=structured|raw)
5. `get-installments` — cronograma de parcelas ativas
6. `get-bills` — faturas fechadas/vencidas
7. `get-bill-summary` — fatura aberta acumulada
8. `manual-update` — sincronização forçada (POST)

🔍 Descoberta via `GET /tools/api/get-api-key-info` → resposta contém `availableTools[]` com a lista completa.

## Auth

- Header: `Authorization: Bearer sk-...`
- Chave `sk-` válida → passa validação
- Chave inválida → `401 invalid_api_key`
- Chave válida sem assinatura → `401 no_subscription` (apenas no MCP; REST funciona)

**Skill atualizada:** `pierre-finance-analise` já contém essas correções.

## Automação — Resumo Financeiro Semanal

- **Script:** `/opt/data/pierre_weekly.py`
- **Cron job:** `c44afdb6be63` — toda segunda 09:00
- **Delivery:** Duas mensagens via Telegram:
  1. 📊 **Resumo Financeiro Semanal** — liquidez, gasto cartão + ritmo, Pix/boleto, projeção até fechamento (dia 19), sobra no dia 26, projeção 3 meses, "só o salário dá conta?"
  2. 🧾 **Análise da Projeção + Cortes** — tendência de déficit, o que cortar com valores, veredito de risco
- **Baseline:** `/opt/data/baseline_financeiro.json`
- **Dados brutos:** `/opt/data/pierre_data/`

## Lições Aprendidas

1. **Sempre testar a rota REST real** antes de assumir que documentação MCP reflete a API disponível no plano gratuito
2. **OperationIds diferem** entre MCP (camelCase: `getAccounts`) e REST (hífen: `get-accounts`)
3. **get-api-key-info é o endpoint de descoberta** — revela o catálogo completo de ferramentas disponíveis
4. **MCP bloqueado ≠ API bloqueada** — a chave pode funcionar numa interface e não em outra