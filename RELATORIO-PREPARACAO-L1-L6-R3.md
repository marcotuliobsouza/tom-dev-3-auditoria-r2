# Tom Dev 3.0 · Relatório técnico da Rodada 3 (Parte A: correções da auditoria · Parte B: proposta de arquitetura)

Para: Marco (CEO) · 24/12/2026 · Branch isolada `homolog/tom-dev-3-0`.

- **Commit-base:** `8930522d71977c1a8281ffaf88eb8a2299fb38ab` (`8930522`, Rodada 2)
- **Commit intermediário da Parte A:** `a4d39c1c871ed04012638364e8819f052044799e` (`a4d39c1`)
- **Commit final da Rodada 3:** `b188da815924edebe4f10a17a34278c906a5b31b` (`b188da8`, Parte B como proposta)
- **Tag `pre-tom-dev-3-0`:** `6a99f9e`

**STATUS: PREPARAÇÃO ISOLADA, AGUARDANDO AUDITORIA INDEPENDENTE E DECISÃO EXPRESSA DO MARCO.** Nada foi aplicado. A Parte B é proposta e não foi implementada em nenhuma regra.

Rótulos usados: `CORRIGIDO E VALIDADO` · `CORRIGIDO, MAS NÃO VALIDADO OPERACIONALMENTE` · `PENDENTE` · `PROPOSTA PARA APROVAÇÃO` · `NÃO APLICÁVEL, COM JUSTIFICATIVA`. "Validado" aqui quer dizer conferido por checagem documental ou estática local; nenhum teste operacional real foi executado.

## 1. Classificação dos itens

| Item | Classificação | Resumo |
| --- | --- | --- |
| A1 · Precedência documental | CORRIGIDO, MAS NÃO VALIDADO OPERACIONALMENTE | Ordem única de 5 níveis no `README.md`, repetida na rastreabilidade e refletida no `METODO.md`. Texto conferido estaticamente; uso por bot real não testado. |
| A2 · Revisor 08 | CORRIGIDO, MAS NÃO VALIDADO OPERACIONALMENTE | Entrada única uniformizada em 8 arquivos; `PRODUCT.md`/`DESIGN.md` definidos como contexto adicional proibido; Combinado registra referências escolhidas e pontos elogiados; registro no git antes de comunicar. Comportamento real do 08 não testado. |
| A3 · Academy e dependências D1–D6 | PENDENTE | Ponteiros e existência conferidos na preparação isolada; D1, D2 (no ambiente oficial), D3, D4, D5 e D6 dependem do ambiente oficial ou de execução real. |
| A4 · Testes operacionais (Aurélia, Vidrolar, cotas) | PENDENTE | Plano objetivo criado (T1–T7). Testes reais não executados; precisam de OK do Marco. |
| A5 · Preservação das regras | CORRIGIDO E VALIDADO | Conferido por diff, hash e busca (seção 5). Aqui "validado" = checagem estática. |
| B5 · Núcleo comum e 3 camadas | PROPOSTA PARA APROVAÇÃO | Diagnóstico, proposta e impactos no doc de proposta. |
| B6 · Pesquisa proativa | PROPOSTA PARA APROVAÇÃO | Idem, com checklist de 8 critérios. |
| B7 · Eficiência e cotas | PROPOSTA PARA APROVAÇÃO | Diagnóstico honesto + política mensurável proposta. |
| B8 · Fluxo de 12 etapas | PROPOSTA PARA APROVAÇÃO | Mapeado ao ciclo atual. |
| B9 · Proteção contra retrabalho | PROPOSTA PARA APROVAÇÃO | Reforço do que já vigora, sem regra nova. |
| Implementar a arquitetura ampliada | NÃO APLICÁVEL, COM JUSTIFICATIVA | O próprio pedido manda não implementar nesta rodada; só apresentar diagnóstico, proposta e impactos. |

## 2. Arquivos alterados na Rodada 3 (`git diff --stat 8930522..HEAD`)

`
 CHANGELOG.md                                       |   4 +
 METODO.md                                          |   4 +-
 README.md                                          |  16 +-
 docs/organograma.md                                |   4 +-
 docs/proposta-arquitetura-ecossistema-tom-dev-3-0.md | 172 +++++  (novo)
 docs/qualidade.md                                  |   2 +-
 docs/rastreabilidade-tom-dev-3-0.md                |  12 +-
 docs/simulacao-controlada-tom-dev-3-0.md           |  34 +++-
 modelos/CHECKLIST-PRONTO.md                        |   2 +-
 modelos/COMBINADO.md                               |   2 +-
 modelos/agentes/08-bar-raiser.md                   |   9 +-
 modelos/bots/skill-qa-porteiro.md                  |   2 +-
 modelos/revisao-08.md                              |   4 +-
 modelos/skills/visual-qa/SKILL.md                  |   4 +-
 14 files changed, 243 insertions(+), 28 deletions(-)
`
`CARTAO.md` não alterado. `skills-propostas/` sincronizada com `modelos/bots/` (só `skill-qa-porteiro.md` mudou, na Parte A).

## 3. Parte A · as correções

### A1 · Precedência
**Precedência final** (igual no `README.md` e em `docs/rastreabilidade-tom-dev-3-0.md`):
1. `CARTAO.md`: TRAVAS FIXAS, inegociáveis, acima de qualquer outra regra.
2. Decisões do CEO formalmente aprovadas e registradas (resto do `CARTAO.md`: papéis, travas do CI, só ecossistema xAI, congelamento até 15/01/2027; demais decisões registradas na `main` ou em ADR).
3. `METODO.md` e padrão operacional aprovado, respeitando os níveis 1 e 2.
4. Demais documentos e instruções complementares.
5. Skills: não criam nem substituem regras; apenas apontam para as fontes oficiais.

Decisão preservada: a ordem da Rodada 2 já punha as TRAVAS FIXAS no topo, as regras aprovadas do CEO no meio e as skills no fim. A de 5 níveis só separa o que antes estava junto no nível 2 (decisões do CEO × `METODO.md` × documentos complementares). O texto diz isso. **Proposta pendente não substitui decisão vigente** está escrito no `README.md` e na rastreabilidade. O `README.md` ("Comece aqui", item 1) e a abertura do `METODO.md`, que diziam que o `METODO.md` "é a regra que manda", agora remetem aos níveis 1 e 2 acima dele. As skills só apontam para "a ordem de precedência única do `README.md`", então não precisaram mudar. O ADR 0008 tem uma "ordem de força" histórica sobre onde a regra é aplicada (trava mecânica, AGENTS, skill, repositório); é registro histórico e não foi alterado.

### A2 · Revisor 08
- Regra uniforme: o 08 recebe **somente o entregável real (prints, capturas reais e diff) e o Combinado aprovado**; a rubrica já pertence ao revisor; não recebe justificativas, defesas, expectativas, avisos, notas, avaliações anteriores nem direcionamento do responsável pela execução (senão `Brief contaminado` e para); revisor novo a cada rodada, com as regras de modelo e a calibração 6/6; revisão gravada no git antes de comunicar o resultado.
- Arquivos alinhados: `METODO.md` regra 6, `modelos/agentes/08-bar-raiser.md`, `modelos/revisao-08.md`, `modelos/skills/visual-qa/SKILL.md`, `modelos/bots/skill-qa-porteiro.md`, `modelos/CHECKLIST-PRONTO.md`, `docs/qualidade.md`, `docs/organograma.md`.
- Contradições removidas em `08-bar-raiser.md`: a linha "**Verdade do produto:** `PRODUCT.md` ... `DESIGN.md` ..." e a frase "se o brief trouxer a justificativa..., ignore-a até dar a nota" (que contradizia "Brief contaminado: pare").
- **Decisão sobre `PRODUCT.md` e `DESIGN.md`:** são documentos do produto e **não são entrada do 08**; mandá-los no pedido é contexto adicional proibido. O que o 08 precisa deles já está com ele (a rubrica `visual-qa` diz que "a lista de vetos já pertence ao revisor") ou fica escrito no Combinado aprovado (referências escolhidas, pedidos e pontos elogiados). O entregável do G2 é o próprio PR-FAQ, que continua sendo o entregável real desse portão.
- `modelos/COMBINADO.md` item 5 agora diz que, depois de aprovado, é o registro que o 08 usa: referências escolhidas e pontos elogiados pelo Marco ficam escritos ali, sem nota paralela.
- Nenhum critério de revisão foi alterado (notas mínimas, eliminatórios e calibração iguais).

### A3 · Academy e dependências
| # | Dependência | Conferência | Situação |
| --- | --- | --- | --- |
| D1 | clone local `/home/box/tom-dev/padrao` | está em `1c6043e`, atrás da `main` `6a99f9e` | PENDENTE |
| D2 | bloco comum `modelos/bots/academy-regras-comuns.md` | existe na branch isolada e em `skills-propostas/` (sha256 `792b0b74…89cf` igual, 3.357 bytes); ausente na `main` e no clone | existe e íntegro só na preparação isolada; PENDENTE no oficial |
| D3 | bot abrir o `CARTAO.md` | as 11 skills propostas citam o `CARTAO.md`, que existe | ponteiro ok; comportamento PENDENTE |
| D4 | caminho relativo do bloco comum | usado pelas 9 skills da Academy; só existe dentro do repositório | PENDENTE (execução real) |
| D5 | skills instaladas são as atuais | nenhuma instalada cita o bloco comum | PENDENTE de OK do Marco |
| D6 | `git pull --ff-only` | não executado (mexeria no clone oficial) | PENDENTE |
Todos os arquivos do padrão citados pelas skills propostas existem na branch. `pesquisa/PENDENTES.md` e `pesquisa/FECHADOS.md` são arquivos do repositório do produto, não do padrão.

### A4 · Plano de validação
Em `docs/simulacao-controlada-tom-dev-3-0.md`, seções 6 e 7. Separa checagem documental/estrutural de teste operacional real. Testes T1–T7, cada um com: o que será testado, resultado que comprova aprovação, evidência a registrar e autorização necessária do Marco.
- T1 Aurélia (ideia nova): lê skill e `CARTAO.md`, aplica a precedência, para e pede OK do Combinado.
- T2 Vidrolar/Academy: abre o bloco comum pelo caminho relativo (D4) e o `CARTAO.md` (D3).
- T3 Revisor 08: pedido limpo × contaminado, registro no git antes de comunicar.
- T4 Limite de 1 pedido por dia por produto.
- T5 Cotas: prioridade da Aurélia sem ultrapassar 70%/85%.
- T6 Clone local e `git pull` (altera ambiente oficial).
- T7 Instalação das skills propostas (aplicação oficial).
**Nenhum foi executado.**

## 4. Parte B · proposta de arquitetura
Documento: `docs/proposta-arquitetura-ecossistema-tom-dev-3-0.md` (novo, marcado PROPOSTA PARA APROVAÇÃO — PENDENTE DE APROVAÇÃO DO CEO). Conteúdo: item 5 (3 camadas, com o que já existe: Núcleo + Trilhas, cartões `modelos/agentes/` 00–14, skills atuais), item 6 (pesquisa proativa sob demanda, checklist de 8 critérios, reutilizar × construir do zero), item 7 (diagnóstico de eficiência e cotas, indicador "resultado útil por unidade de cota"), item 8 (12 etapas com critério de conclusão, protótipo ≠ produto pronto), item 9 (proteção contra retrabalho e sobrecarga do Marco) e lista priorizada Essencial × Opcional. Nenhum arquivo normativo foi alterado pela Parte B (diff `a4d39c1..b188da8` só tem o doc novo e 1 linha no `CHANGELOG.md`).

**Essencial:** auditoria e decisão do Marco; decidir sobre as regras de 22/12; confirmar o limite diário; resolver D1, D2 e D4; testes operacionais T1–T5 com OK; medir consumo real atual.
**Opcional:** checklist de pesquisa; indicador de eficiência; detalhar protótipo/MVP/pós-lançamento; trilhas novas só com produto real; papel de manutenção.

## 5. Preservação das regras (checagem estática)
- 3 travas fixas: `git diff pre-tom-dev-3-0 HEAD -- CARTAO.md` = 0 linhas; sha256 `c3792903…d4453d` igual; `cmp` idêntico.
- 5 aprovações: `CARTAO.md` l.4 intacta; regra 8 do `METODO.md` não alterada na Rodada 3.
- Limite de 1 pedido de decisão ou entrega por dia por produto: presente no `METODO.md` regra 8, na trilha de jogo e em `docs/como-o-marco-usa.md`.
- Revisão, limites de tentativas e publicação: regra 6 só ganhou esclarecimentos; Trava 2 e regras de publicação não alteradas; calibração, CI e scripts sem mudança na Rodada 3.
- Só ecossistema xAI: contagens de nomes de fora iguais à base (claude 22, openai 7, gpt 85, gemini 1, opus 1, fable 1).
- Congelamento até 15/01/2027: `CARTAO.md` l.29–30 intacto; exceção segue PENDENTE DE APROVAÇÃO FINAL DO CEO.
- Nenhum arquivo apagado ou renomeado desde a base.

## 6. Evidências dos testes executados (estáticos, locais, sem cota)
Registro completo: `/workspace/tom-dev-3-0-staging/TESTES-RODADA-3.txt`.
- `conferir-padrao.sh`: exit 0, "Padrão coerente: 0 pendência." (em `a4d39c1` e em `b188da8`).
- `diff -r modelos/bots ../skills-propostas`: 0 diferenças.
- Precedência: os 5 níveis aparecem no `README.md` e na rastreabilidade; 0 frases antigas de precedência.
- Revisor 08: 0 menções antigas contraditórias; "Entrada única do 08" presente nos 8 arquivos; `PRODUCT.md`/`DESIGN.md` definidos como não entrada em 6 arquivos.
- GitHub `tom-dev-br/tom-dev-padrao` `main`: `6a99f9e`; branch `homolog/tom-dev-3-0` não existe no GitHub (0).
- `/home/box/tom-dev/padrao`: `1c6043e`, `main`, só `?? scripts/__pycache__/` (já existia).
- Skills instaladas x backup: `diff -r` idêntico; os 30 originais-chave do `SOMAS.txt` conferem.
- Backups: os 3 arquivos conferem com `SOMAS.txt` (sha256 e md5); bundles com histórico completo.

## 7. Pendências (não validadas)
1. Testes operacionais reais T1–T7 (Aurélia, Vidrolar, 08, limite diário, cotas, clone, instalação): não executados.
2. D1, D2 (oficial), D3, D4, D5, D6.
3. Consumo real da semana de 17–23/12: não medido.
4. Decisão do Marco: regras de 22/12 já valem no padrão ou seguem pendentes.
5. Confirmação do Marco sobre o limite diário restaurado.
6. OK final do Marco sobre a proposta e sobre a exceção ao congelamento.
7. Parte B inteira: PROPOSTA PARA APROVAÇÃO.

## 8. Proibições absolutas
Sem merge, sem push, `main` intacta (`6a99f9e`); skills instaladas intactas; `CARTAO.md` idêntico; nada copiado para o ambiente oficial; nenhum arquivo arquivado ou removido; nenhum produto publicado; nenhum teste com cota ou custo; nada publicado em Gist ou repositório nesta rodada.

## 9. Entregáveis e SHA-256
| # | Entregável | Caminho |
| --- | --- | --- |
| 1 | Relatório | `/workspace/tom-dev-3-0-staging/RELATORIO-PREPARACAO-L1-L6-R3.md` |
| 2 | Diff só da Rodada 3 | `/workspace/tom-dev-3-0-staging/DIFF-CORRECOES-RODADA-3.patch` (`git diff 8930522..HEAD`) |
| 3 | Diff consolidado | `/workspace/tom-dev-3-0-staging/DIFFS-COMPLETOS.patch` (cópia igual: `DIFFS-COMPLETOS-R3.patch`) |
| 4 | Arquivos alterados | seção 2 |
| 5 | Evidências | seção 6 e `TESTES-RODADA-3.txt` |
| 6 | Pendências operacionais | seção 7 |
| 7 | Plano Aurélia e Vidrolar | `docs/simulacao-controlada-tom-dev-3-0.md` seção 7 |
| 8 | Diagnóstico de eficiência e cotas | doc de proposta, item 7 |
| 9 | Proposta de arquitetura | doc de proposta, itens 5, 6 e 9 |
| 10 | Fluxo de 12 etapas | doc de proposta, item 8 |
| 11 | Melhorias Essencial × Opcional | doc de proposta, fim; seção 4 |
| 12 | Hashes e commits | topo e tabela abaixo |

SHA-256 dos patches (o hash deste relatório fica fora dele, porque incluí-lo mudaria o próprio hash):
| Arquivo | Bytes | Linhas | SHA-256 |
| --- | --- | --- | --- |
| `DIFF-CORRECOES-RODADA-3.patch` | 58.987 | 449 | `497163dc32ad27b07a90b52b809f3dc6642578075e4e90a6ea2d88b3a627a9c8` |
| `DIFFS-COMPLETOS.patch` (= `DIFFS-COMPLETOS-R3.patch`) | 461.471 | 3.531 | `6b6effc235f553e48973a8a99c8ee17d55d4eecada467192759d9ace9068a9a9` |


**STATUS: PREPARAÇÃO ISOLADA, AGUARDANDO AUDITORIA INDEPENDENTE E DECISÃO EXPRESSA DO MARCO.**
