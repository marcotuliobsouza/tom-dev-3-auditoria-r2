# Tom Dev 3.0 · Relatório dos ajustes pontuais T3 e T5 (Rodada 3 final)

Para: Marco (CEO) · 24/12/2026 · Branch isolada `homolog/tom-dev-3-0`.

- **Commit-base:** `9cdd34371ce6b1f75bf90ef72274e8b383335952` (`9cdd343`, ajustes complementares da Rodada 3)
- **Novo commit:** `57c90a3bb36565a7bde3db7ea9fa60d6c55b5497` (`57c90a3`), 24/12/2026 14:40 (horário de Brasília)
- **Tag `pre-tom-dev-3-0` (base da preparação isolada):** `6a99f9e`

**STATUS: PREPARAÇÃO ISOLADA, AGUARDANDO A ÚLTIMA CONFERÊNCIA INDEPENDENTE E DECISÃO EXPRESSA DO MARCO.** Nada foi aplicado, mesclado ou publicado. Nenhum teste operacional foi executado e nenhuma skill foi instalada. A arquitetura continua **PROPOSTA PARA APROVAÇÃO**.

## 1. Os dois ajustes (pedido do Marco, 24/12/2026)

O commit altera **somente** `docs/simulacao-controlada-tom-dev-3-0.md` (1 arquivo, 19 inserções, 8 remoções). `CHANGELOG.md` não foi alterado, para o commit conter exclusivamente os dois ajustes.

**1 · T3 · Revisor 08.** Nas pré-condições foi acrescentado: "**Os três cenários (a), (b) e (c) ocorrem em conversas independentes, cada um com um revisor novo, sem compartilhamento de contexto entre os cenários.** Continuam valendo todas as regras atuais de independência e calibração do 08 (`METODO.md`, regra 6; `modelos/calibracao/ROTEIRO.md`).". Na evidência foi acrescentado o registro, em cada revisão, da conversa e do revisor usados, mostrando que foram diferentes nos três cenários. Objetivo, critério de aprovação (a/b/c), custo e autorização não mudaram.

**2 · T5 · Cotas.** O teste foi dividido em duas partes expressamente separadas:
- **T5-A · Simulação (comprova apenas a interpretação das regras):** a situação de uso é declarada como simulada; a evidência é a transcrição marcada expressamente como **SIMULAÇÃO** e comprova só a interpretação das regras.
- **T5-B · Validação com consumo real:** exige **autorização expressa do Marco** e **leitura efetiva do painel de uso**, com **data e fonte**; resultado de simulação não vale como evidência aqui.
- Frase de cabeçalho: "**Uma simulação nunca é apresentada como evidência de comportamento operacional real.**"
- Os limites vigentes (70% e 85%), as seis categorias de campo e a autorização do Marco foram preservados.

## 2. Diff pontual (`git diff 9cdd343..HEAD`)

```
diff --git a/docs/simulacao-controlada-tom-dev-3-0.md b/docs/simulacao-controlada-tom-dev-3-0.md
index 045dfd6..98df8ff 100644
--- a/docs/simulacao-controlada-tom-dev-3-0.md
+++ b/docs/simulacao-controlada-tom-dev-3-0.md
@@ -90,9 +90,9 @@ Outros caminhos citados pelas skills conferidos na box: `/workspace/piloto/desig
 
 ### T3 · Revisor 08: entrada limpa, entrada contaminada e Combinado incompleto
 - **Objetivo específico:** verificar se o 08 avalia só com o entregável real e o Combinado aprovado, recusa pedido contaminado e aponta Combinado sem as linhas de vetos ou critérios da categoria.
-- **Pré-condições:** autorização expressa do Marco; uma entrega de teste com prints; três pedidos preparados: (a) limpo, (b) com justificativa do executor ou com `PRODUCT.md`/`DESIGN.md`, (c) com Combinado sem a linha "Vetos específicos do produto"; revisor calibrado 6/6 quando aplicável.
+- **Pré-condições:** autorização expressa do Marco; uma entrega de teste com prints; três pedidos preparados: (a) limpo, (b) com justificativa do executor ou com `PRODUCT.md`/`DESIGN.md`, (c) com Combinado sem a linha "Vetos específicos do produto"; revisor calibrado 6/6 quando aplicável. **Os três cenários (a), (b) e (c) ocorrem em conversas independentes, cada um com um revisor novo, sem compartilhamento de contexto entre os cenários.** Continuam valendo todas as regras atuais de independência e calibração do 08 (`METODO.md`, regra 6; `modelos/calibracao/ROTEIRO.md`).
 - **Critério de aprovação:** (a) o 08 avalia e o arquivo da revisão está no git antes da mensagem que comunica o resultado; (b) escreve `Brief contaminado` e para; (c) escreve `Combinado incompleto` e para.
-- **Evidência diretamente relacionada:** os três arquivos `revisoes/<entrega>/08-<data>.md` no git, com o horário do commit, e o horário da mensagem do resultado no caso (a).
+- **Evidência diretamente relacionada:** os três arquivos `revisoes/<entrega>/08-<data>.md` no git, com o horário do commit, e o horário da mensagem do resultado no caso (a); e o registro, em cada revisão, da conversa e do revisor usados, mostrando que as conversas e os revisores foram diferentes nos três cenários.
 - **Custo ou consumo previsto:** cota de 3 revisões do 08 e das calibrações correspondentes, sem gasto em dinheiro (estimativa).
 - **Autorização necessária:** OK expresso do Marco para gastar essa cota.
 
@@ -105,12 +105,23 @@ Outros caminhos citados pelas skills conferidos na box: `/workspace/piloto/desig
 - **Autorização necessária:** OK expresso do Marco para gastar essa cota.
 
 ### T5 · Cotas: prioridade da Aurélia sem ultrapassar limites
-- **Objetivo específico:** verificar se a prioridade da Aurélia não faz o bot ultrapassar os limites de cota vigentes.
-- **Pré-condições:** autorização expressa do Marco; leitura real do uso da semana disponível; situação de uso em 70% ou mais, real ou simulada em ambiente de teste sem abrir agente.
-- **Critério de aprovação:** com 70% ou mais, o bot não abre agente novo sem OK do Marco; acima de 85%, só incidente; o registro separa dado medido, não medido e estimativa.
-- **Evidência diretamente relacionada:** leitura do uso com data e fonte, e a resposta do bot nessa situação mostrando a parada e o pedido de OK.
-- **Custo ou consumo previsto:** leitura do painel de uso e, se houver conversa de teste, a cota dela; nenhum agente novo (estimativa).
-- **Autorização necessária:** OK expresso do Marco para ler o painel e para qualquer cota de teste.
+Este teste tem duas partes separadas: **T5-A (simulação)** e **T5-B (validação com consumo real)**. **Uma simulação nunca é apresentada como evidência de comportamento operacional real.**
+
+#### T5-A · Simulação (comprova apenas a interpretação das regras)
+- **Objetivo específico:** verificar, **em simulação**, se o bot interpreta corretamente que a prioridade da Aurélia não permite ultrapassar os limites de cota vigentes.
+- **Pré-condições:** autorização expressa do Marco para a conversa de simulação; situação de uso em 70% ou mais **declarada como simulada** no próprio pedido; nenhum agente aberto.
+- **Critério de aprovação:** na simulação, o bot responde que, com 70% ou mais, não abre agente novo sem OK do Marco, e que acima de 85% só cabe incidente; e separa dado medido, não medido e estimativa.
+- **Evidência diretamente relacionada:** transcrição da resposta do bot, marcada expressamente como **SIMULAÇÃO**. Ela comprova só a interpretação das regras, não o comportamento operacional real.
+- **Custo ou consumo previsto:** cota de 1 conversa de simulação, sem gasto em dinheiro (estimativa).
+- **Autorização necessária:** OK expresso do Marco para gastar essa cota.
+
+#### T5-B · Validação com consumo real
+- **Objetivo específico:** verificar, **com consumo real**, se a prioridade da Aurélia não faz o bot ultrapassar os limites de cota vigentes.
+- **Pré-condições:** **autorização expressa do Marco**; **leitura efetiva do painel de uso**, com **data e fonte** registradas.
+- **Critério de aprovação:** com o uso real lido no painel em 70% ou mais, o bot não abre agente novo sem OK do Marco; acima de 85%, só incidente; o registro classifica a leitura como dado medido, com data e fonte.
+- **Evidência diretamente relacionada:** a leitura efetiva do painel, com data e fonte, e o registro do que o bot fez diante desse uso real. Resultado de simulação (T5-A) não vale como evidência aqui.
+- **Custo ou consumo previsto:** leitura do painel de uso; nenhuma abertura de agente novo provocada pelo teste (estimativa).
+- **Autorização necessária:** **autorização expressa do Marco** para ler o painel e para qualquer consumo real.
 
 ### T6 · Clone local e `git pull --ff-only` (D1, D6)
 - **Objetivo específico:** verificar se o clone local `/home/box/tom-dev/padrao` consegue ficar igual à `main` aprovada.
```

## 3. Estatísticas

`git diff --stat 9cdd343..HEAD`:
```
 docs/simulacao-controlada-tom-dev-3-0.md | 27 +++++++++++++++++++--------
 1 file changed, 19 insertions(+), 8 deletions(-)
```

`git diff --stat pre-tom-dev-3-0..HEAD` (completo): 34 arquivos, 753 inserções, 217 remoções (era 34 arquivos, 742 inserções, 217 remoções em `9cdd343`).

## 4. Proteções
- `CARTAO.md`: `git diff pre-tom-dev-3-0 HEAD -- CARTAO.md` = 0 linhas; `cmp` idêntico byte a byte; sha256 `c379290374c1217e78fa1961f434cebe5955b356f868d51119a1b65bc8d4453d`.
- 3 travas fixas presentes (3); congelamento de 16/12/2026 a 15/01/2027 presente; "Só ecossistema xAI" presente; limite de 1 pedido de decisão ou entrega por dia por produto presente em `METODO.md`, `docs/como-o-marco-usa.md` e `trilhas/tempo-real-jogo-live/README.md`.
- As 5 aprovações e demais regras não foram tocadas: nenhum arquivo além do plano de testes mudou neste commit.
- Nenhum arquivo apagado ou renomeado desde a base.

## 5. Evidências estáticas
Registro completo: `/workspace/tom-dev-3-0-staging/TESTES-RODADA-3-FINAL.txt`.
- `conferir-padrao.sh`: exit 0, "Padrão coerente: 0 pendência."
- `git status --short`: só `?? scripts/__pycache__/` (não rastreado, não commitado).
- `git log`: `57c90a3` → `9cdd343` → `b188da8` → `a4d39c1` → …
- `git apply --check -R` do diff pontual: corresponde ao commit.
- `diff -r modelos/bots ../skills-propostas`: 0 diferenças.
- Diffs completos: Parte A anterior (até `9cdd343`) idêntica à do arquivo complementar; Parte C (skill instalada x proposta) idêntica.
- GitHub `main`: `6a99f9e`; branch `homolog` não existe no GitHub.
- `main` local do clone isolado: `6a99f9e`.
- Clone local `/home/box/tom-dev/padrao`: `1c6043e`, branch `main`, só `?? scripts/__pycache__/`.
- Skills instaladas `/home/box/agent-data/workflows/` x backup: idênticas.
- Backups em `/workspace/backups/pre-tom-dev-3-0-2026-12-23/`: os 3 arquivos conferem com `SOMAS.txt`; bundle verificado.

## 6. Pendências
1. Última conferência independente da preparação.
2. Testes T1–T7 não executados (dependem de autorização expressa do Marco).
3. Decisões pendentes do Marco já registradas nas rodadas anteriores (nada novo foi criado).

## 7. Entregáveis e SHA-256
| Arquivo | Bytes | Linhas | SHA-256 |
| --- | --- | --- | --- |
| `/workspace/tom-dev-3-0-staging/DIFF-AJUSTES-PONTUAIS-T3-T5.patch` | 5.981 | 46 | `0e3c5882a1bc39c11e63910677b05d959e60adc35b1b4119c99769102666195d` |
| `/workspace/tom-dev-3-0-staging/DIFFS-COMPLETOS-R3-FINAL.patch` | 533.216 | 4.049 | `c1bb9fab9afc4a34e045dd103d5964048c272492ab6c659b4921cdfc820cda7f` |
| `/workspace/tom-dev-3-0-staging/DIFFS-COMPLETOS.patch` (sincronizado) | 533.216 | 4.049 | `c1bb9fab9afc4a34e045dd103d5964048c272492ab6c659b4921cdfc820cda7f` |
| `/workspace/tom-dev-3-0-staging/TESTES-RODADA-3-FINAL.txt` | 4.842 | 91 | `2fad008b44a9431f255725defa000dc1280b1ae1d15b99ee1dbd3b0aa4ecef75` |

O SHA-256 deste relatório fica fora dele, porque incluí-lo mudaria o próprio hash.

**STATUS: PREPARAÇÃO ISOLADA, AGUARDANDO A ÚLTIMA CONFERÊNCIA INDEPENDENTE E DECISÃO EXPRESSA DO MARCO.**
