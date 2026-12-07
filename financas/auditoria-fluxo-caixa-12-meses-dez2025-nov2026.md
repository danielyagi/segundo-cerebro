# Auditoria de Fluxo de Caixa — 12 Meses (Dez/2025 a Nov/2026)

## Realizada em: 06/12/2026
## Fonte: Pierre Finance REST API (plano Básico)
## Contas conectadas: Itaú (corrente + poupança) + 3 cartões de crédito

---

## Resumo Geral

| Indicador | Valor |
|---|---|
| Receita Bruta Total (12m) | R$ 541.238 |
| Salário Base Mensal | R$ 23.000 |
| Extras acima do salário base | R$ 265.486 |
| Renda Conservadora (base + 50% extras) | R$ 34.062/mês |
| Despesa Total de Consumo (cartão + débito) | R$ ~494k/ano (*pendente: divergência na classificação) |

---

## Contas Mapeadas

| ID | Nome | Tipo | Subtipo | Saldo (06/12) |
|---|---|---|---|---|
| `ca65cb8b-...` | itau | BANK | SAVINGS_ACCOUNT | R$ 0,00 |
| `11aaeba3-...` | itau | BANK | CHECKING_ACCOUNT | R$ 1.330,54 |
| `d2f770f5-...` | Samsung Itaú Visa | CREDIT | CREDIT_CARD | R$ 3.499,82 |
| `bae0990a-...` | PERSONNALITE MULT MC BLACK | CREDIT | CREDIT_CARD | R$ 106,18 |
| `402d7143-...` | PERSONNALITE THE ESSENTIAL | CREDIT | CREDIT_CARD | R$ 28.650,60 |
| `84dc9fc8-...` | Carteira | BANK | SAVINGS | R$ 0,00 |

Cartão principal de gastos: `402d7143-...` (PERSONNALITE THE ESSENTIAL).

---

## Receita — Análise Mensal

| Mês | Total Recebido | Acima R$ 23k | Eventos |
|---|---|---|---|
| Dez/2025 | R$ 31.217 | R$ 8.217 | 3 eventos (10, 19, 19) — provável 13º |
| Jan/2026 | R$ 76.458 | R$ 53.458 | 5 eventos — pico atípico |
| Fev/2026 | R$ 23.187 | R$ 187 | 2 eventos (base) |
| Mar/2026 | R$ 37.807 | R$ 14.807 | 3 eventos |
| Abr/2026 | R$ 22.773 | R$ 0 | 2 eventos (abaixo da base) |
| Mai/2026 | R$ 143.164 | R$ 120.164 | 5 eventos — PLR/bônus + possível troca de carro |
| Jun/2026 | R$ 22.978 | R$ 0 | 2 eventos (base) |
| Jul/2026 | R$ 38.190 | R$ 15.190 | 3 eventos |
| Ago/2026 | R$ 23.965 | R$ 965 | 3 eventos |
| Set/2026 | R$ 39.756 | R$ 16.756 | 3 eventos |
| Out/2026 | R$ 40.930 | R$ 17.930 | 3 eventos |
| Nov/2026 | R$ 40.810 | R$ 17.810 | 4 eventos |

**Padrão observado:** Salário entra nos dias 10 e 25 (base R$ 23k). Extras variáveis (~R$ 14k/mês em meses comuns) são essenciais para cobrir despesas — o salário base não é suficiente.

---

## Núcleo Fixo (Grupo A + Aline + Sazonais)

### Grupo A — Custos Fixos Rígidos (~R$ 9.894/mês)

| Item | Valor Mensal | Observação |
|---|---|---|
| Escola Mackenzie (Inst. Presbiteriano + Cellep) | R$ 4.227 | Anglo 2027: estimativa R$ 4.500/mês |
| Financiamento Imobiliário (parcela 021-025/420) | R$ 1.026 | Caiu de R$ 5.692 para R$ 1.026 após jul/2026 |
| Empréstimos Midway + Portoseg (média 12m) | R$ 1.391 | Total R$ 16.688 em 12 meses |
| Moradia/Condomínio (média 12m) | R$ 1.834 | R$ 22.012/ano |
| Telecom + Energia + Internet (média 12m) | R$ 894 | R$ 10.736/ano |
| Saúde + Taxas Bancárias/Cartão + Seguro | R$ 307 | |

**Grupo A como % da renda base (R$ 23k): ~43%** — acima da faixa saudável (< 40%).

### Aline (Cartão + PIX) — R$ 11.171/mês
- Cartão não conectado (média 6m): R$ 10.246/mês
- PIX (média 6m): R$ 925/mês

### Grupo C — Sazonais/Anuais (R$ 1.423/mês de provisão)

| Item | Valor Anual |
|---|---|
| IPVA 2026 | R$ 6.095 (5× R$ 1.219,07) |
| IPTU | R$ 2.192 |
| Seguro de Vida Metropolitan | R$ 8.019 |
| Seguro Auto/Residencial Porto | R$ 612 |
| Multa Detran | R$ 156 |
| **Total** | **R$ 17.075** |

**Núcleo Fixo Total = R$ 22.488/mês** (Grupo A + Aline + Sazonais)

---

## Financiamento Imobiliário

- **Sistema:** Indefinido (provavelmente SAC ou Price com amortização antecipada)
- **Evolução:** Parcela 014/420 (dez/25): R$ 5.692 → Parcela 025/420 (nov/26): R$ 1.026
- **Queda abrupta:** A partir de jul/2026 (parcela 021/420) cai para ~R$ 1.026
- **Hipótese:** Amortização parcial do saldo devedor em jun/2026 (boletos Itaú de R$ 20.000 + R$ 30.000 + R$ 5.465 podem ter sido amortização)
- **Saldo devedor:** Não disponível nos extratos

---

## Viagem EUA (Dez/2026 — Jan/2027)

| Item | Valor | Status |
|---|---|---|
| Airbnb HMTW8YYK4 (parcelas 1-6) | 6× R$ 1.765,85 | Pagando |
| Airbnb HMDAPKWW9 (parcelas 1-6) | 6× R$ 2.108,07 | Pagando |
| Booking.com | R$ 5.781 | Pago |
| **Total cartão pago (até nov/26)** | **R$ 25.137** | |
| **Parcelas restantes (dez/26 + jan/27)** | **R$ 7.748** | |
| Wise USD 10.370 × R$ 5,20 | R$ 53.924 | Não aparece nos extratos (Wise não conectada) |

---

## Cenários Orçamentários

| Cenário | Custo Total | Teto Grupo B (/mês) | /semana | /dia | Aporte/mês (renda conservadora) |
|---|---|---|---|---|---|
| A (R$ 25k/mês) | R$ 25.000 | R$ 2.512 | R$ 580 | R$ 84 | R$ 9.062 |
| B (R$ 22k/mês) | R$ 22.000 | −R$ 488 | R$ 0 | R$ 0 | R$ 12.062 |

**Nota:** No cenário B, o núcleo fixo (R$ 22.488) já supera o teto. É preciso redução estrutural.

---

## Meta R$ 5.000.000 aos 50 anos (108 meses)

| Cenário de Rentabilidade | Aporte Mensal Necessário |
|---|---|
| Real 4% a.a. | R$ 38.078/mês |
| Real 6% a.a. (base) | R$ 34.106/mês |
| Real 8% a.a. | R$ 30.577/mês |
| Nominal 9% a.a. | R$ 30.861/mês |
| Nominal 10,5% a.a. | R$ 27.279/mês |
| Nominal 12% a.a. | R$ 23.980/mês |

**Gap atual (real 6%):** R$ 34.106 − R$ 1.413 = **R$ 32.693/mês**

---

## Indicadores de Alerta

| Indicador | Valor | Status |
|---|---|---|
| Liquidez Imediata | R$ 1.330,54 | 🔴 Crítico |
| Déficit Cartão (float) | ~R$ 30.926 | 🔴 Crítico |
| Reserva 3 meses (núcleo A) necessária | R$ 29.682 | 🔴 Não existe |
| Grupo A / Renda Base | 43% | 🟡 Acima do recomendado (40%) |

## Plano de 90 Dias

1. **Dias 1-30:** Zerar float do cartão (usar parte dos R$ 100k do BTG para quitar faturas de ~R$ 30.926)
2. **Dias 31-60:** Quitar empréstimos caros (Midway/Portoseg) — R$ 16.688/ano em serviço
3. **Dias 61-90:** Constituir reserva de liquidez (R$ 29.682 = 3 meses do núcleo fixo)
4. **Após 90 dias:** Ativar aporte de longo prazo

---

## Divergências da API Pierre Finance (a investigar)

1. Compras no cartão com `type=CREDIT` (sinal positivo): ~R$ 107k em 12 meses de difícil classificação
2. Categoria "Postos de gasolina" com R$ 233k em créditos na conta corrente — provável erro de classificação da API
3. 8 lançamentos "Serviços" sem identificação clara (R$ 577 a R$ 10.000)
4. Lançamentos "None" (sem categoria) nos cartões: R$ 12k na conta corrente + R$ 1.511 nos cartões

---

## Dados Brutos Salvos

- `/opt/data/pierre_12m/` — 12 arquivos JSON (um por mês, dez/2025 a nov/2026)
- `/opt/data/baseline_financeiro.json` — baseline de 28/11/2026 (atualizar após auditoria)
- `/opt/data/pierre_data/` — dados anteriores (jun-nov/2026)
