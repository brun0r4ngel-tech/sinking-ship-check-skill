---
name: sinking-ship-check
description: Verificar prontidão de projeto de código antes de deploy e diagnosticar problemas em produção com checklist operacional de Security, Database, Deployment e Code. Use quando o usuário pedir auditoria de projeto, preflight de deploy, revisão de segurança básica, health check de backend/frontend, ou plano de ação para incidentes em apps que criamos.
---

# Sinking Ship Check

Executar auditoria rápida e objetiva para decidir se um projeto está pronto para subir.

## Saída padrão

Sempre entregar:
1. **Status geral**: READY | PARTIAL | BLOCKED
2. **Score por domínio**: Security, Database, Deployment, Code (0-10)
3. **Falhas críticas** com evidência (arquivo, endpoint, log, comando)
4. **Plano de correção por prioridade** (P0, P1, P2)
5. **Próximo passo executável**

## Fluxo de execução

### 1) Security
Checar no mínimo:
- Segredos expostos em frontend/repo
- Autenticação em rotas sensíveis
- HTTPS e redirect HTTP->HTTPS
- CORS sem wildcard em produção
- Validação server-side de input
- Rate limit em auth/rotas críticas
- Hash de senha seguro (bcrypt/argon2)
- Expiração de token/sessão
- Logout invalidando sessão no servidor

### 2) Database
Checar no mínimo:
- Backup configurado **e restore testado**
- Queries parametrizadas (sem concatenação insegura)
- Separação dev/prod
- Pool de conexão
- Migrações versionadas
- Usuário de app sem privilégio root

### 3) Deployment
Checar no mínimo:
- Variáveis de ambiente corretas no runtime
- SSL válido
- Firewall mínimo (80/443 público; demais fechadas)
- Gerenciador de processo (PM2/systemd/docker restart policy)
- Plano de rollback
- Staging validado antes de produção

### 4) Code
Checar no mínimo:
- Sem logs de debug indevidos em produção
- Tratamento de erro em operações assíncronas
- Estados de loading e erro no UI
- Paginação em endpoints de lista
- `npm audit` (ou equivalente) sem críticos pendentes

## Regra de decisão

- **READY**: sem P0 e com score >= 8 em todos os domínios
- **PARTIAL**: sem P0, mas com algum domínio entre 5-7
- **BLOCKED**: qualquer P0

## Coleta de evidência (ajustar ao stack)

```bash
# Segredos hardcoded
grep -RIn --exclude-dir=node_modules -E "(API_KEY|SECRET|TOKEN|PASSWORD|PRIVATE_KEY)" .

# CORS/headers/auth (exemplo)
grep -RIn --exclude-dir=node_modules -E "cors|helmet|jwt|auth|session" .

# Logs de runtime (docker)
docker ps
docker logs --tail=200 <container>

# Dependências vulneráveis
npm audit --omit=dev
```

## Quando houver problema

Se qualquer check falhar, ler e seguir imediatamente:
- `references/incident-playbook.md`

Aplicar primeiro contenção e continuidade do negócio, depois correção definitiva.
