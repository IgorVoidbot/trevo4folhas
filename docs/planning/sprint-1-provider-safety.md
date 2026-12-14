# Sprint 1 — proteção contra respostas atrasadas e replay

Data: 14/12/2026 UTC (13/12 no horário de Brasília). Branch `feat/sprint-1-provider-safety`, em worktree isolada `/tmp/trevo-sprint1-provider-safety`, baseada em `origin/main` no commit `c656cc4`, conferido após fetch. Requisitos: S1.06, RF-23, US-11 e hierarquia transacional do PRD §8.4.

## Correções

- Uma seleção em quarentena só volta a `OPEN` com timestamp estritamente posterior ao último conhecido. Repetir o preço anterior após resposta inválida, regressiva ou sem preço não libera a oferta nem permite confirmar bilhetes pendentes.
- Timestamp conhecido e não futuro de uma resposta rejeitada permanece como limite de ordenação em `provider_updated_at`, sem substituir a odd histórica. `provider_status=INVALID` continua bloqueando a seleção; timestamp isolado não comprova preço válido. Recuperação exige nova evidência válida. Não há nova coluna ou alteração de migration.
- A sync captura o início da consulta de agenda antes do HTTP e entrega esse instante à transação de importação. Esperar pelo lock não transforma a resposta em uma observação nova. Uma resposta anterior à última observação persistida é ignorada; com instante igual, não remove suspensão conhecida. Datas ausentes/futuras de observação são recusadas antes da escrita.
- Os três relógios de cotação, agenda e estado continuam independentes. O instante local da consulta de agenda não é prova de timestamp emitido pelo fornecedor; os limites experimentais e a homologação continuam obrigatórios.

## Verificação

**BUILD SUCCESS; 204 testes, zero falhas, erros ou ignorados** na suíte completa desta rodada. JaCoCo mediu 130/130 linhas de `ImportService` (100%) e 111/119 de `CatalogSyncService` (93,3%); esses números não representam cobertura de todos os cenários de integração. Comando: `JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 ./mvnw -o -B -ntp spotless:check verify`, com PostgreSQL 16 descartável via Testcontainers. Log: `/tmp/trevo-s1-provider-verify-final.log`; XMLs e cobertura em `target/surefire-reports/` e `target/site/jacoco/` da worktree. Spotless aprovado; nenhuma alteração em assets exigiu checks frontend. Resultados de 31/10 são históricos.

A primeira tentativa revelou falta de tipo explícito em um parâmetro SQL nulo, corrigida com cast para `timestamptz`. A rodada seguinte encontrou um teste que restaurava o relógio para um instante anterior; foi ajustado para avançar monotonamente, preservando a rejeição de confirmação e os snapshots. Esses resultados intermediários não são apresentados como aprovação.

Regressões: replay após quarentena com timestamp posterior; recuperação somente com evidência mais recente; agenda atrasada versus suspensão; observação futura/ausente com rollback; captura do início da consulta no coordenador; recusa de confirmação após replay e preservação de snapshots. As suítes existentes cobrem sync concorrente com confirmação e suspensão administrativa.

## Pendências e retomada

S1.06 continua aberta: fluxo administrativo de reagendamento com identidade distinta e vínculo explícito; documentação integral e mapeamentos homologados; amostra real não vazia de odds; execução real do adapter; reconciliação de quota com o diagnóstico autenticado anterior. Nenhuma chamada autenticada é autorizada pela presença desta documentação ou pelos testes com fixtures. Sync permanece desligada.

A branch original `feat/public-home-default`, o commit `00224cf` e as alterações da IDE no clone principal foram preservados. Sprint 5 e redesign são trabalhos independentes e não foram incorporados a esta branch. Não executar merge ou deploy sem autorização explícita.
