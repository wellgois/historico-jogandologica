# 📈 JogandoLógica — Diário de Evolução

Histórico de decisões técnicas e incidentes da plataforma de jogos
educacionais **JogandoLógica** (jogandologica.site), usada em sala de
aula com alunos do Ensino Fundamental II. Este diário registra a
evolução da engenharia — arquitetura de dados, confiabilidade e
governança — mais do que features de produto.

> Frontend estático (HTML/JS) servido por Nginx, backed por dois
> projetos Supabase (app principal + banco de questões). O ranking
> público (*Hall da Fama*) é servido por um endpoint que unifica quatro
> fontes de atividade.

---

## 2026-07 · Pipeline de dados pseudonimizado ponta a ponta

- **Feed diário de atividade em produção.** Export automático (cron
  06:00 UTC) que lê o Postgres de produção, unifica as **4 fontes** de
  atividade (jogos, dever, lógika, trabalhos) num schema comum e
  versiona um CSV por dia num repositório Git.
- **Pseudonimização (HMAC-SHA256) como requisito de projeto.** Por
  envolver dados de menores, o identificador do participante é hasheado
  com *pepper* secreto que vive só no servidor; PII direta (nomes,
  senhas, tokens) é descartada na origem. Decisão de governança tomada
  antes de qualquer dado sair do ambiente.
- **Correção de fonte de dados.** O export lia um endpoint-stub
  desconectado do banco (retornava zero registros); reescrito para
  consultar o Postgres direto via `psql`, restaurando o fluxo real.

## 2026-06 · Confiabilidade do ranking (Hall da Fama)

- **Bug de decaimento de pontuação diagnosticado e corrigido.** A query
  do ranking retornava uma linha por sessão com `LIMIT` sobre sessões
  individuais; sessões antigas de alunos inativos eram empurradas pra
  fora ao longo do tempo, fazendo scores exibidos "decaírem". Corrigido
  agregando as fontes num subselect com `GROUP BY` por equipe/turma/
  escola antes do limite.
- **Deduplicação de pontos entre fontes.** Identificado duplo-contagem
  entre a fonte lógika e o snapshot cumulativo no painel do aluno;
  ajuste cirúrgico preservando as demais visões.

## 2026-04 · Novos modos e endurecimento

- **Módulo de Raciocínio Lógico** integrado ao Dever de Casa, com
  revisor de gabarito baseado em LLM para corrigir chaves de resposta
  geradas automaticamente.
- **"Chuva de Tabuada"** adicionado ao player de jogos do aluno.
- Múltiplas iterações de UI do painel do aluno (autologin, hierarquia
  de visualização, ajustes de ranking), rastreadas por backups datados.

## 2026-03 · Base do painel e ranking público

- Estruturação do **painel do aluno** e do endpoint de **ranking
  público** que unifica as fontes de atividade.
- Início do versionamento sistemático por backups datados do frontend
  (posteriormente migrado para controle de versão adequado).

---

### Notas de engenharia

- **Fonte da verdade única:** o ranking e o export analítico derivam do
  mesmo conjunto de tabelas, evitando divergência entre o que o aluno
  vê e o que é exportado.
- **Idempotência:** o export diário só materializa mudança quando há
  atividade nova, mantendo o histórico limpo e auditável.
