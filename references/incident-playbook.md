# Incident Playbook (quando der problema)

Usar este plano quando o projeto estiver com erro em produção, falha de deploy, vulnerabilidade crítica ou comportamento inconsistente.

## Objetivo

Restaurar operação com o menor risco e com evidência clara.

## Fase 0 — Classificação rápida (5 min)

Classificar incidente:
- **P0**: serviço indisponível, vazamento de segredo, corrupção/perda de dados
- **P1**: função crítica degradada sem perda total
- **P2**: falha parcial com workaround

Definir:
- Escopo impactado (API, frontend, DB, auth)
- Primeira evidência (log, endpoint, erro reproduzível)

## Fase 1 — Contenção imediata

Executar ações de baixo risco para parar dano:
1. Congelar novos deploys
2. Se necessário, rollback para última versão estável
3. Revogar/rotacionar segredos expostos
4. Limitar superfície (WAF/firewall/rate limit temporário)
5. Proteger dados (snapshot/backup antes de mudanças)

## Fase 2 — Diagnóstico guiado

Ordem padrão:
1. **Runtime**: processo no ar? health endpoint responde?
2. **Config**: env vars, URLs, credenciais, flags
3. **Rede**: DNS, SSL, portas, proxy/reverse proxy
4. **Banco**: conectividade, pool, locks, migração recente
5. **Código**: último commit/deploy, regressão, stack trace

Registrar evidências objetivas por item.

## Fase 3 — Correção segura

1. Aplicar correção mínima e reversível
2. Evitar refactor amplo durante incidente
3. Validar em staging (quando possível)
4. Promover para produção com janela controlada
5. Confirmar métricas/health pós-fix

## Fase 4 — Validação pós-incidente

Checklist:
- Endpoint crítico OK
- Fluxo de login/ação principal OK
- Erro original não reproduz
- Sem novos erros críticos em log
- Performance dentro do esperado

## Fase 5 — Fechamento e prevenção

Entregar resumo final:
- Causa raiz (fato vs hipótese)
- Impacto real
- Linha do tempo curta
- Ação corretiva aplicada
- Itens preventivos com prioridade

## Plano de execução sugerido por prioridade

### P0 (agora)
- Restaurar serviço (rollback/hotfix)
- Bloquear vetor de risco (segredo, auth, endpoint aberto)
- Confirmar continuidade mínima

### P1 (hoje)
- Corrigir causa raiz
- Adicionar teste de regressão
- Ajustar monitoramento/alerta

### P2 (próxima janela)
- Melhorias estruturais
- Hardening adicional
- Limpeza técnica pós-incidente

## Modelo de resposta para o usuário

```text
Status: BLOCKED (P0)
Impacto: <o que quebrou>
Evidência: <arquivo/log/comando>
Contenção aplicada: <ação>
Correção aplicada: <ação>
Validação: <resultado>
Próximo passo: <ação objetiva>
```
