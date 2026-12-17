# NovaPay · AWS Infrastructure Assessment with AI Agents

> **Infra & Operations case study:** a hands-on operational assessment of a payments platform running on AWS. A team of AI agents (Claude Code) did the work, and a human engineer reviewed every plan and every finding.

![Capa do estudo de caso](images/cover.png)

**Autor:** William Medeiros Silva · AI SRE (Artificial Intelligence Site Reliability Engineer) | AI Platform Engineer | Forward Deployed Engineer
**Papel no projeto:** Infrastructure & Operations Engineer
**Trilha:** Trilha 1 · Infra & Operations, The Cloud Bootcamp

---

## Índice

1. [Resumo em 30 segundos](#1-resumo-em-30-segundos)
2. [Contexto do cenário](#2-contexto-do-cenário)
3. [Regras do jogo: escopo e guardrails](#3-regras-do-jogo-escopo-e-guardrails)
4. [Arquitetura](#4-arquitetura)
5. [O time de agentes](#5-o-time-de-agentes)
6. [Metodologia, fase a fase](#6-metodologia-fase-a-fase)
7. [Achados em detalhe](#7-achados-em-detalhe)
8. [Matriz de priorização](#8-matriz-de-priorização)
9. [O runbook de incidentes](#9-o-runbook-de-incidentes)
10. [Galeria de evidências](#10-galeria-de-evidências)
11. [Decisões técnicas e por quê](#11-decisões-técnicas-e-por-quê)
12. [Limitações e próximos passos](#12-limitações-e-próximos-passos)
13. [Aprendizados](#13-aprendizados)
14. [English summary](#14-english-summary)

---

## 1. Resumo em 30 segundos

| | |
|---|---|
| **Pergunta da liderança** | “O que a gente tem rodando, e o que pode quebrar?” |
| **Abordagem** | Agentes de IA, somente leitura, executando comandos pelo AWS Systems Manager e consultando o CloudWatch |
| **Controle humano** | Todo plano de agente passou por revisão e aprovação explícita antes de rodar |
| **Resultado** | 6 riscos operacionais mapeados, 1 corrigido durante o projeto, os outros priorizados para a liderança |
| **Entregáveis** | `INVENTORY.md`, `RUNBOOK.md` e `FINDINGS.md` |

---

## 2. Contexto do cenário

A NovaPay é uma plataforma de pagamentos fictícia, baseada em um cenário real de fintech e implantada na minha própria conta AWS para este exercício. A loja de exemplo atendida pela plataforma é a **Bean & Bloom Coffee**.

O ambiente tem duas metades bem diferentes:

- **Moderna (serverless):** CloudFront + S3 para as páginas, API Gateway, Lambda `novapay-api`, DynamoDB (`payments`, `refunds`, `payouts`, `ledger`) e um bucket S3 de recibos.
- **Legada (EC2):** uma instância `t4g.micro` com Amazon Linux, `novapay-payouts-legacy`, que todo dia às 18:00 (horário de Austin) chama `POST /api/payouts/run` e repassa o dinheiro do dia para o lojista.

Não havia documentação nem inventário, e quem administrava o servidor legado já tinha saído. O único mapa disponível era a página `/status` da própria plataforma, com vários itens em vermelho e nenhuma explicação.

> ⚠️ Este é um projeto de estudo. Eu não trabalhei na NovaPay: conduzi um assessment operacional em um ambiente de laboratório que reproduz um cenário real.

---

## 3. Regras do jogo: escopo e guardrails

Antes de qualquer comando, escrevi o `CLAUDE.md`, a memória compartilhada dos agentes. As regras principais:

| Regra | Como foi aplicada |
|---|---|
| **Somente leitura** | O agente só roda comandos de inspeção (`df`, `du`, `ss`, `cat`, `sshd -T`). Qualquer mudança vira proposta no runbook. |
| **Planejar antes de agir** | O agente apresenta o plano, para e espera o meu “go”. |
| **Segredos nunca aparecem** | Se um arquivo contém senha ou token, o agente registra *que existe*, nunca *o valor*. |
| **Sem SSH, sem senhas** | Acesso ao servidor só via SSM Run Command. |
| **Identidade própria e limitada** | O agente tem um usuário AWS somente leitura e um token GitHub fine-grained restrito a um único repositório. As credenciais ficam no cofre de segredos do HQ. |
| **Recursos marcados** | Tudo que pertence ao cenário tem a tag `project=novapay`, e o agente não sai desse perímetro. |

---

## 4. Arquitetura

![Arquitetura da solução](images/architecture.png)

Fluxo de trabalho:

```text
Engenheiro ──(pedido + aprovação)──► Claude Code (AI Workforce One HQ)
                                         │
             ┌───────────────────────────┼─────────────────────────────┐
             ▼                           ▼                             ▼
  aws ssm send-command          CloudWatch (métricas,          git commit / push
  (EC2 legado, read-only)       logs, alarmes)                 (repositório privado)
             │                           │                             │
             └──────────────► INVENTORY · RUNBOOK · FINDINGS ◄─────────┘
```

---

## 5. O time de agentes

Cada agente é um arquivo Markdown em `.claude/agents/`, com função, ferramentas permitidas e limites próprios.

| Agente | Função | Permissões | Status |
|---|---|---|---|
| `infra-engineer` | Faz o inventário, investiga e escreve runbook e achados | Leitura na AWS, escrita no repositório | ✅ Ativo |
| `security-reviewer` | Revisa o runbook procurando correções inseguras ou vazamento de dados | Somente leitura | ✅ Ativo |
| `oncall-engineer` | Responder a alertas | — | 🕓 Planejado |
| `network-engineer` | Revisar security groups e rotas | — | 🕓 Planejado |

A separação é proposital: quem escreve a correção não é quem aprova se ela é segura.

---

## 6. Metodologia, fase a fase

**Fase 1: Preparação**
- Criação da identidade do agente (AWS e GitHub) com o menor privilégio possível.
- Escrita do `CLAUDE.md` e das definições dos agentes.

**Fase 2: Inventário (somente leitura)**
- O `infra-engineer` propõe um plano de 5 checagens no servidor legado e eu aprovo.
- Via SSM: uso de disco, maiores diretórios, agendamentos em `/etc/cron.d`, portas abertas e configuração efetiva do `sshd`.
- No lado serverless: alarmes e métricas das Lambdas e do API Gateway no CloudWatch.
- Resultado: `ops/INVENTORY.md`.

**Fase 3: Runbook**
- Um cartão por achado, todos com a mesma estrutura fixa (seção 9).
- O `security-reviewer` revisa e as observações dele entram nos cartões 1, 3 e 4.

**Fase 4: Comunicação**
- `ops/FINDINGS.md`: uma página para a liderança de engenharia, em linguagem de negócio (dinheiro, clientes, dados), com a ordem de correção.

Exemplo do formato de comando usado (valores reais substituídos):

```bash
aws ssm send-command \
  --instance-ids <instance-id> \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["df -h /","du -xh / --max-depth=2 | sort -rh | head"]' \
  --comment "novapay read-only inventory"
```

---

## 7. Achados em detalhe

### 🔴 R1 · Disco do servidor legado a 93%
- **Sintoma:** restam só 602 MB livres de 8 GB.
- **Causa raiz:** `/var/log/novapay/payouts-debug.log` tem 5,5 GB. Um cron (`/etc/cron.d/novapay-debug`) grava 40 linhas de DEBUG a cada 10 minutos, e não existe configuração de logrotate para a NovaPay.
- **Impacto:** com o disco cheio, a rotina de payouts falha e o lojista não recebe.
- **Correção proposta:** desativar o cron de debug, truncar o log com backup prévio e criar um `/etc/logrotate.d/novapay`.

### 🔴 R2 · Payout executado duas vezes por noite
- **Sintoma:** todo dia aparecem dois payouts idênticos para a mesma conta, às 18:00:04 e às 18:00:05.
- **Causa raiz:** dois agendamentos fazem a mesma coisa: `/etc/cron.d/novapay-payouts` e um esquecido, `/etc/cron.d/payouts-old`.
- **Impacto:** só nas noites de 14 a 16/dez, US$ 1.093,31 foram pagos a mais.
- **Status:** ✅ `payouts-old` desativado, com backup do arquivo antes da edição (cartão 1 do runbook).
- **Pendente:** conciliação financeira dos valores duplicados e uma chave de idempotência na API de payouts.

### 🔴 R3 · SSH aberto ao mundo com login de root
- **Sintoma:** o security group `novapay-legacy-sg`, gerenciado à mão, libera a porta `22/tcp` para `0.0.0.0/0`.
- **Agravante:** `permitrootlogin yes` no `sshd`. A autenticação por senha está desligada, o que reduz o risco mas não o elimina.
- **Correção proposta:** remover a regra (o acesso já é feito por SSM) e definir `PermitRootLogin no`.

### 🔴 R4 · Página de admin antiga exposta, com senha padrão
- **Sintoma:** `novapay-admin.service` (Python `BaseHTTP`) escuta em `0.0.0.0:8081`, liberada para `0.0.0.0/0`.
- **Causa raiz:** `admin.py` tem uma senha padrão escrita no código, e `payouts.py` tem um token fixo no cabeçalho `x-legacy-token`.
- **Impacto:** quem descobrir a página pode alterar para onde vão os pagamentos.
- **Correção proposta:** fechar a porta, parar o serviço e rotacionar a senha e o token, movendo ambos para o Secrets Manager.

### 🟠 R5 · Backups parados há 40 dias, e só no próprio servidor
- **Sintoma:** o backup mais recente tem 40 dias e o bucket de backups está vazio.
- **Impacto:** se o servidor for perdido, os dados não voltam.
- **Correção proposta:** consertar o job, enviar os backups para o S3 com versionamento e criar um alarme de “backup mais velho que 24 h”.

### 🟠 R6 · API sem nenhum alarme
- **Sintoma:** nenhum alarme do CloudWatch para a Lambda `novapay-api` nem para o API Gateway.
- **Impacto:** se o checkout quebrar, quem avisa é o cliente.
- **Correção proposta:** alarmes de erros 5XX, latência p99 e `Errors`/`Throttles` da Lambda, enviados para um tópico SNS de plantão.

---

## 8. Matriz de priorização

| Prioridade | Achado | Por que nessa ordem |
|---|---|---|
| **P0 (agora)** | R2 · payout duplicado | Perda de dinheiro real a cada noite (✅ estancado) |
| **P0 (agora)** | R4 · admin exposto | Permite desviar pagamentos |
| **P0 (agora)** | R3 · SSH root aberto | Porta de entrada para tudo o resto |
| **P1 (esta semana)** | R1 · disco 93% | Data previsível para parar os pagamentos |
| **P1 (esta semana)** | R5 · backups | Sem recuperação possível hoje |
| **P2 (próximo ciclo)** | R6 · alarmes | Reduz o tempo de detecção de qualquer incidente futuro |

---

## 9. O runbook de incidentes

O `RUNBOOK.md` tem cinco cartões, todos com os mesmos rótulos, para serem lidos por quem estiver de plantão às 3 da manhã:

```text
SINTOMA         → o que você vê
CONFIRMAR       → o comando somente leitura que prova
CORREÇÃO SEGURA → a mudança mínima, com backup antes
VERIFICAR       → como saber que funcionou
ESCALAR         → quem chamar se não funcionar
```

A revisão do `security-reviewer` mudou três cartões. Um exemplo: o cartão 4 passou a exigir cópia de segurança do arquivo de cron antes de qualquer edição.

---

## 10. Galeria de evidências

> Todas as imagens foram conferidas antes da publicação: sem ID de conta, sem IP público, sem tokens e sem e-mails.

| # | O que comprova | Imagem |
|---|---|---|
| 01 | Token do agente restrito a um único repositório, sem permissões de usuário | ![01](images/01-agent-token.png) |
| 02 | Escolha das permissões mínimas do token | ![02](images/02-token-permissions.png) |
| 03 | Repositório privado do time com `.claude/`, `ops/` e `CLAUDE.md` | ![03](images/03-team-repo.png) |
| 04 | R1: saída de `df`/`du`, ausência de logrotate e o cron de debug | ![04](images/04-disk-93.png) |
| 05 | R2: payouts duplicados, com os dois arquivos de cron identificados | ![05](images/05-duplicate-payouts.png) |
| 06 | R3/R4: portas abertas, `sshd` e security group (IP ocultado) | ![06](images/06-exposure.png) |
| 07 | Histórico de commits, do inventário à revisão de segurança | ![07](images/07-commit-history.png) |

---

## 11. Decisões técnicas e por quê

- **SSM em vez de SSH:** não há chave para vazar nem porta para abrir, e cada comando fica registrado na AWS com autor e horário.
- **Agente somente leitura:** na primeira passada em um ambiente desconhecido, o maior risco é o próprio investigador quebrar alguma coisa.
- **Plano antes do “go”:** a revisão humana acontece *antes* da execução, quando ainda é barato dizer não.
- **Um segundo agente para revisar:** o mesmo modelo que escreveu a correção tende a não enxergar os próprios pontos cegos.
- **Repositório de trabalho privado + cópia pública limpa:** o histórico interno tem valores reais da conta, e o portfólio não.

---

## 12. Limitações e próximos passos

- O inventário cobre o servidor legado e a camada serverless. Rede (VPC, rotas, NACLs) fica para o agente `network-engineer`.
- Os valores duplicados foram medidos nas noites visíveis. A conciliação completa depende do ledger.
- Próximos passos: colocar o security group sob Terraform, ativar o `oncall-engineer` ligado aos novos alarmes e substituir o servidor legado por uma Lambda agendada pelo EventBridge.

---

## 13. Aprendizados

1. **Um bom `CLAUDE.md` vale mais que um bom prompt.** Regras escritas uma vez valem para todas as sessões.
2. **Confiar, mas verificar.** Cada achado do agente foi conferido na saída bruta do comando antes de entrar no relatório.
3. **O perigo do legado é o esquecido.** Um cron antigo, um log sem rotação e uma porta “temporária” fazem mais estrago que qualquer bug novo.

---

## 14. English summary

**What:** an AI-agent-driven operational assessment of a payments platform (serverless app + legacy EC2 payouts server) deployed in my own AWS account, based on a real fintech scenario.

**How:** Claude Code agents with scoped, read-only identities, running commands through AWS Systems Manager and querying CloudWatch. Every plan was human-approved, and a second, independent agent reviewed the runbook for security.

**Findings:** 6 operational risks: a disk at 93% from an unrotated debug log; payouts running twice per night (US$ 1,093.31 overpaid in three nights, now stopped); root SSH open to the internet; a legacy admin page with a default password on port 8081; backups 40 days old and never copied off the host; and an API with no alarms.

**Deliverables:** inventory, a 5-card incident runbook, and a prioritized remediation plan written in business terms.

---

**William Medeiros Silva** · AI SRE | AI Platform Engineer | Forward Deployed Engineer
[LinkedIn](<seu-link-do-linkedin>)

🎓 Trilha 1 · Infra & Operations, The Cloud Bootcamp.
Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp). · Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).