# Tom Dev 3.0 · Relatório da preparação isolada · rodada 2 de correções

Para: Marco (CEO) · 23/12/2026 · Branch isolada `homolog/tom-dev-3-0`, commit da rodada 2: `8930522` (anterior: `d9d6a2b`).

**STATUS FINAL: PREPARAÇÃO ISOLADA, AGUARDANDO NOVA AUDITORIA E APROVAÇÃO EXPLÍCITA DO MARCO.**

Nada foi aplicado. Não houve merge, push, mudança na `main`, troca de skill instalada, atualização de cópia local, arquivamento, exclusão, mudança em bot ou produto, nem teste prático com cota.

## 1. Arquivos alterados nesta rodada

15 arquivos, 129 linhas acrescentadas e 31 retiradas:
- Alterados: `CHANGELOG.md`, `METODO.md`, `README.md`, `docs/custo-e-limites.md`, `docs/qualidade.md`, `docs/rastreabilidade-tom-dev-3-0.md`, `docs/regras-ceo-tom-dev-3-0.md`, `modelos/CHECKLIST-PRONTO.md`, `modelos/agentes/08-bar-raiser.md`, `modelos/bots/skill-qa-porteiro.md`, `modelos/registro-consumo-cota.md`, `modelos/revisao-08.md`, `modelos/skills/visual-qa/SKILL.md`, `trilhas/tempo-real-jogo-live/README.md`.
- Criado: `docs/simulacao-controlada-tom-dev-3-0.md`.
- `CARTAO.md`: não alterado.
- `skills-propostas/`: sincronizada com `modelos/bots/` da branch (só a `skill-qa-porteiro.md` mudou nesta rodada).

## 2. Diff completo das correções

- Só a rodada 2: `/workspace/tom-dev-3-0-staging/DIFF-CORRECOES-RODADA-2.patch`.
- Tudo desde a base, mais skills instaladas x propostas: `/workspace/tom-dev-3-0-staging/DIFFS-COMPLETOS.patch`.
- No git: `git -C /workspace/tom-dev-3-0-staging/padrao-isolado diff d9d6a2b HEAD`.

## 3. As seis correções

**1. Precedência.** O `README.md` agora tem uma ordem só: (1) TRAVAS FIXAS do `CARTAO.md`, acima de tudo; (2) demais regras vigentes e já aprovadas pelo CEO na `main`; (3) skills, que não guardam regra. Diz também que **proposta pendente não substitui regra vigente** até o OK final. `docs/regras-ceo-tom-dev-3-0.md` separa: as regras de 22/12 foram ditas pelo CEO e estão na skill instalada, mas não estão na `main`, então ficam pendentes de OK final para entrar no padrão; o CEO Intent Engine e as ideias de engenharia são propostas novas. `docs/rastreabilidade-tom-dev-3-0.md` repete a mesma ordem e essa separação. **Ponto para o Marco decidir:** se ele considera as regras de 22/12 já aprovadas como regra do padrão, basta ele dizer isso.

**2. Combinado e autonomia.** Nova seção no fim do `METODO.md`: o Combinado precisa do OK do Marco antes de começar quando é produto ou ideia nova, mudança de escopo de negócio ou qualquer item que toque as 5 aprovações. Correção pequena dentro do aprovado segue sem novo Combinado. Escolha intermediária de gosto ou referência não é aprovação obrigatória. Nenhum gasto, publicação, envio a terceiros, mudança do padrão ou decisão exclusiva do dono acontece sem a aprovação correspondente, e a autonomia do bot nunca autoriza essas ações. A regra 8 ganhou uma frase com esse aviso.

**3. Revisor 08.** A entrada única ficou no `METODO.md` regra 6: somente o entregável real (prints, capturas reais e diff) e o Combinado aprovado; a rubrica já pertence ao revisor; proibido enviar expectativas, justificativas, avisos, defesas, notas ou avaliações anteriores. Alinhei o ciclo do `METODO.md`, `modelos/revisao-08.md`, `modelos/agentes/08-bar-raiser.md`, `skill-qa-porteiro`, `modelos/CHECKLIST-PRONTO.md`, `modelos/skills/visual-qa/SKILL.md` e `docs/qualidade.md`. Antes, esses textos diziam que o 08 recebia também a rubrica. Revisor novo a cada rodada, independência e calibração 6/6 e registro no git continuam como estavam. Busca final: 0 frases antigas de entrada.

**4. Limite de 1 pedido por dia.** Investigação: a frase "É no máximo 1 pedido de decisão ou entrega por dia por produto" estava na regra 8 do `METODO.md` na `main` `6a99f9e` e saiu no commit `1032bb7` (L2, 23/12/2026), quando a regra 8 foi reescrita para as 5 aprovações. Também saiu da trilha de jogo no commit `d9d6a2b`. Continuou em `docs/como-o-marco-usa.md`. As decisões do CEO de 17/12 (#51, #52, #53 e `CARTAO.md`) não falam desse limite. **Não há comprovação de retirada pelo CEO**, então restaurei a regra no `METODO.md` regra 8 e na trilha, marcada como mantida até esclarecimento do Marco.

**5. Skills e simulação.** As 9 skills da Academy propostas apontam para `modelos/bots/academy-regras-comuns.md` (2 vezes cada) e para o `CARTAO.md`; as 2 principais apontam para o `CARTAO.md`. Documentei 6 dependências de carregamento (D1 a D6) em `docs/simulacao-controlada-tom-dev-3-0.md`: clone local atrasado; bloco comum ausente na `main` e no clone local; skills propostas dependem de o bot abrir o `CARTAO.md`; caminho relativo do bloco comum pode não ser entendido a partir da pasta da skill instalada; skills instaladas ainda são as atuais; falha possível do `git pull`. O mesmo documento traz roteiros passo a passo para Aurélia e Vidrolar, com arquivos lidos, regra que vence e pontos onde o bot para pedindo OK. É roteiro documental: nenhum bot foi chamado.

**6. Cotas e registros.** `docs/custo-e-limites.md` e `modelos/registro-consumo-cota.md` agora usam 3 classes: **dado medido** (leitura real com data e fonte), **dado não medido** (sem leitura; nunca preenchido com estimativa) e **possibilidade de medição** (fonte que existe e pode ser lida, mas não é consumo). Hipótese fica fora das três e nunca é consumo real. Acrescentei "Prioridade não é autorização": a prioridade da Aurélia não permite ultrapassar 70%, 85%, a reserva de 20% nem a Trava 2. As leituras de 09/12 (69,5%) e 16/12 (96,3%) estão como dado medido; a semana de 17 a 23/12 está como não medido.

## 4. Testes

Registro: `/workspace/tom-dev-3-0-staging/TESTES-RODADA-2.txt` e `/workspace/tom-dev-3-0-staging/dry-run-r2.txt`.

**Executados (locais, sem cota):**
- `conferir-padrao.sh` na branch: saída 0, "Padrão coerente: 0 pendência."
- `diff -r` `modelos/bots/` x `skills-propostas/`: 0 diferenças.
- `CARTAO.md`: `cmp` e `sha256sum` iguais à base `6a99f9e`.
- Ponteiros: as 9 skills da Academy citam o bloco comum e o `CARTAO.md`; as 2 principais citam o `CARTAO.md`.
- Arquivos citados nos roteiros existem na branch.
- Entrada do 08: 0 frases antigas restantes fora do histórico.
- Limite diário presente no `METODO.md` regra 8, na trilha de jogo e no resumo do Marco.
- Fora da xAI: contagem de Claude, OpenAI, GPT, Gemini, Opus e Fable igual à base. Uma linha do `visual-qa` aparece como nova no diff só porque foi reescrita; a citação bibliográfica "OpenAI" já existia nela.
- "4 momentos" como regra de chamada: só na nota histórica do `METODO.md`.

**Ainda não testados:**
- Testes práticos com bots reais (Aurélia e Vidrolar), que gastam cota e precisam de OK do Marco.
- Se um bot abre o `CARTAO.md` e o bloco comum e resolve o caminho relativo (D3, D4).
- Consumo real da semana de 17 a 23/12.

## 5. CARTAO.md

Idêntico byte a byte à base `6a99f9e` (`cmp` sem diferença; sha256 `c3792903…3d4453d` nos dois).

## 6. main, skills instaladas e cópias locais

- `main` no GitHub: `6a99f9e`, sem a branch `homolog/tom-dev-3-0`.
- `main` do clone isolado: `6a99f9e`.
- `/home/box/tom-dev/padrao`: `1c6043e`, `main`, só `?? scripts/__pycache__/`, que já existia.
- `/home/box/agent-data/workflows/`: `diff -r` contra o backup idêntico.

## 7. Backups e rollback

- Os 3 backups em `/workspace/backups/pre-tom-dev-3-0-2026-12-23/` conferem com `SOMAS.txt` (`sha256sum -c`: OK).
- Os dois bundles têm histórico completo.
- A tag `pre-tom-dev-3-0` continua em `6a99f9e`.
- Rollback: abandonar a branch isolada desfaz tudo, porque nada foi aplicado. Se algo for aplicado depois, restaurar skills do `skills-instaladas-backup.tar.gz`, voltar o padrão à tag por reversão aprovada, ou restaurar do bundle.

## 8. Relatório atualizado

Este arquivo é o relatório atualizado. O anterior (`RELATORIO-PREPARACAO-L1-L6.md`) foi mantido.

## Pendências abertas

- OK final do Marco sobre toda a proposta e sobre a exceção ao congelamento até 15/01/2027.
- Decisão do Marco: as regras de 22/12 já valem como regra do padrão ou ficam pendentes?
- Confirmação do Marco sobre o limite de 1 pedido por dia (restaurado por falta de prova de retirada).
- Dependências de carregamento D1 a D6.
- Conjunto lido pela Academy maior que o instalado hoje (apontado na rodada 1).
- Testes práticos não rodados.

**STATUS FINAL: PREPARAÇÃO ISOLADA, AGUARDANDO NOVA AUDITORIA E APROVAÇÃO EXPLÍCITA DO MARCO.**
