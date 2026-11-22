# Gemma 4 E2B no Hermes (Alfred) via Ollama

**Data:** 2026-11-22
**Contexto:** Integração do modelo Gemma 4 E2B (instrução 2B) no Hermes rodando no Alfred (VPS bc6r, 8 vCPUs, 31 GiB RAM, sem GPU).

## Resumo

O Gemma 4 E2B (identificador Ollama: `gemma4:e2b`) foi integrado com sucesso ao Hermes no Alfred, com ferramentas (tool-calling) funcionando. A chave do sucesso foi configurar o contexto para **65.536 tokens** — abaixo disso o Hermes recusa usar ferramentas.

## Passos Realizados

### 1. Identificação do Modelo
- **Modelo:** `gemma4:e2b` (Gemma 4 E2B — instruction-tuned, ~2B parâmetros)
- **Comando pull:** `ollama pull gemma4:e2b`
- **Contexto total do modelo:** 131.072 tokens (`n_ctx_train`)

### 2. Configuração do Ollama no Alfred
- **Arquivo:** `/docker/ollama-1in7/docker-compose.yml`
- **Variável alterada:**
  ```yaml
  - OLLAMA_CONTEXT_LENGTH=32768  →  OLLAMA_CONTEXT_LENGTH=65536
  ```
- **Recreate:** `docker compose up -d --force-recreate ollama`

### 3. Configuração do Hermes no Alfred
- **Comandos executados no container:**
  ```bash
  hermes config set model.ollama_num_ctx 65536
  hermes config set model.context_length 65536
  docker restart hermes-agent-bc6r-hermes-agent-1
  ```

### 4. Validação
- Hermes respondeu: *"Gemma no Hermes com ferramentas validado"*
- Config check passou (`hermes config check` → exit 0)
- Health endpoints: Hermes 200, Ollama 200
- Log confirma: `llama_context: n_ctx_seq = 65536`

### 5. Uso de Memória
- Gemma4:e2b com contexto 65K: **~8,5 GiB RAM**
- RAM disponível após carregamento: ~8,3 GiB (de 31 GiB total)
- Configurado `OLLAMA_NUM_PARALLEL=1` para evitar sobrecarga

## Lições Aprendidas

1. **Contexto mínimo de 64K é necessário** para o Hermes aceitar usar ferramentas com um modelo Ollama local
2. O Ollama precisa ter `OLLAMA_CONTEXT_LENGTH` na composição E o Hermes precisa `model.ollama_num_ctx` e `model.context_length` consistentes
3. Gemma 4 E2B tem capacidade total de 131K mas com 65K já funciona para tool-calling
4. O aviso `n_ctx_seq (65536) < n_ctx_train (131072)` é esperado e não impede funcionamento

## Comandos de Verificação

```bash
# Ver configuração do Hermes
hermes config get model.ollama_num_ctx
hermes config get model.context_length
hermes config get model.aliases.gemma4

# Ver Ollama env
docker exec ollama env | grep OLLAMA_CONTEXT_LENGTH

# Testar (no container Hermes)
hermes chat -q "Responda apenas: Gemma no Hermes validado." --oneshot --provider Ollama -m gemma4:e2b -Q
```

## Arquivos Relacionados
- `/docker/ollama-1in7/docker-compose.yml` — configuração do Ollama
- `/opt/data/config.yaml` — configuração do Hermes