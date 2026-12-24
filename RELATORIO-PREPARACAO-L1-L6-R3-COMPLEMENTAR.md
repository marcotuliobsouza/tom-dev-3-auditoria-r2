# Tom Dev 3.0 · Relatório dos ajustes complementares da Rodada 3

Para: Marco (CEO) · 24/12/2026 · Branch isolada `homolog/tom-dev-3-0`.

- **Commit-base:** `b188da815924edebe4f10a17a34278c906a5b31b` (`b188da8`, Rodada 3 com a Parte B como proposta)
- **Novo commit:** `9cdd34371ce6b1f75bf90ef72274e8b383335952` (`9cdd343`)
- **Tag `pre-tom-dev-3-0`:** `6a99f9e`

**STATUS: PREPARAÇÃO ISOLADA, AGUARDANDO NOVA AUDITORIA INDEPENDENTE E DECISÃO EXPRESSA DO MARCO.** Nada foi aplicado. A arquitetura continua **PROPOSTA PARA APROVAÇÃO**. Nada foi publicado no GitHub nem no Gist nesta rodada.

Rótulos: `CORRIGIDO E VALIDADO` · `CORRIGIDO, MAS NÃO VALIDADO OPERACIONALMENTE` · `PENDENTE` · `PROPOSTA PARA APROVAÇÃO` · `NÃO APLICÁVEL, COM JUSTIFICATIVA`. "Validado" = conferido por checagem estática local; nenhum teste operacional foi executado.

## 1. Classificação

| Item | Classificação | Resumo |
| --- | --- | --- |
| 1 · Revisor 08 e requisitos individuais | CORRIGIDO, MAS NÃO VALIDADO OPERACIONALMENTE | Quadro "Onde o 08 encontra cada informação" em `modelos/revisao-08.md`, apontado pelo `METODO.md` e por `08-bar-raiser.md`; "Registro para o revisor 08" no `modelos/COMBINADO.md`. `PRODUCT.md`/`DESIGN.md` continuam fora do pedido. Comportamento real do 08 não testado. |
| 2 · Pesquisa proativa | PROPOSTA PARA APROVAÇÃO | Seção C2 da proposta: 6 gatilhos, formato de retorno, xAI só para modelos de IA. |
| 3 · Jogos e softwares fora das trilhas | PROPOSTA PARA APROVAÇÃO | Seção C3: atendimento por núcleo + especialistas + ficha do produto; 5 critérios para trilha nova. |
| 4 · Indicadores de eficiência | PROPOSTA PARA APROVAÇÃO | Seção C4: 7 fatores e 4 regras explícitas. |
| 5 · Plano de testes T1–T7 | CORRIGIDO E VALIDADO | Os 7 testes têm os 6 campos (conferido por contagem). Execução real: PENDENTE. |
| 6 · Proteções | CORRIGIDO E VALIDADO | `CARTAO.md` idêntico; demais regras preservadas (seção 4). |
| Executar testes operacionais | PENDENTE | Dependem de autorização expressa do Marco. |

## 2. Arquivos alterados (`git diff --stat b188da8..HEAD`)

`
 CHANGELOG.md                                       |  2 +
 METODO.md                                          |  5 +-
 docs/proposta-arquitetura-ecossistema-tom-dev-3-0.md | 69 +++++
 docs/simulacao-controlada-tom-dev-3-0.md           | 74 +++++--
 modelos/COMBINADO.md                               |  8 +++
 modelos/agentes/08-bar-raiser.md                   |  7 +-
 modelos/bots/skill-qa-porteiro.md                  |  2 +-
 modelos/revisao-08.md                              | 15 ++++-
 modelos/skills/visual-qa/SKILL.md                  |  4 +-
 9 files changed, 165 insertions(+), 21 deletions(-)
`
`CARTAO.md` e `README.md` não alterados. `skills-propostas/` sincronizada (só `skill-qa-porteiro.md` mudou).

Nota de histórico: o commit foi refeito uma vez antes de qualquer publicação, porque a primeira versão (`eecc601`) repetia o quadro em 3 arquivos e o `conferir-padrao.sh` acusou "texto repetido" (1 pendência). O quadro ficou só em `modelos/revisao-08.md`, e os outros dois arquivos apontam para ele.

## 3. Os ajustes

**1 · Revisor 08.** A regra que impede mandar `PRODUCT.md` e `DESIGN.md` foi mantida. A lacuna era que o texto anterior dizia que "a lista de vetos pertence ao revisor", sem mostrar onde ela estaria, já que o `PRODUCT.md` não vai no pedido. Agora:
| Informação | Onde fica |
| --- | --- |
| Rubrica geral | `modelos/skills/visual-qa/SKILL.md`, que o revisor já tem |
| Vetos específicos do produto | Combinado aprovado, linha "Vetos específicos do produto" (copiada sem comentário; em jogo ou live, as travas do `CARTAO.md` também valem) |
| Referências escolhidas pelo Marco | Combinado aprovado, item 5 |
| Pontos elogiados pelo Marco | Combinado aprovado, itens 5 e 6 |
| Critérios específicos da categoria | Combinado aprovado, linha "Critérios específicos da categoria" (copiada da trilha, só critérios verificáveis) |
| Redesenho: o que mudou | entregável real, folha antes/depois |

Se faltar uma dessas linhas, o 08 escreve `Combinado incompleto` e para, sem receber `PRODUCT.md`, `DESIGN.md` ou explicação do executor. Frases que presumiam os vetos com o revisor: 0 restantes. Nenhum critério de revisão mudou.

**2 · Pesquisa proativa (proposta, C2).** Proativa, mas só por necessidade e dentro do orçamento; sem pesquisa automática contínua. Os 6 gatilhos estão escritos. Retorno obrigatório: recomendação principal, benefício, riscos e fontes verificáveis, em português simples. Esclarecido: a restrição xAI vale para modelos de IA; Blender, Unreal Engine, GitHub, bibliotecas, SDKs, frameworks e softwares de terceiros podem ser avaliados e usados, respeitando licença, segurança e autorização do Marco.

**3 · Jogos e softwares fora das trilhas (proposta, C3).** Tabela de atendimento para jogos independentes e comerciais, Unreal/Blender, modelagem/animação/VFX/áudio/gameplay/otimização, apps e softwares fora de ERP e mobile, e web, APIs, automações e serviços: núcleo comum (Camada A) + especialistas (Camada B) + ficha do produto (Camada C), usando a trilha mais parecida. Cinco critérios objetivos para criar trilha nova, sem criar trilha agora.

**4 · Indicadores de eficiência (proposta, C4).** Sete fatores: cota realmente consumida, custo financeiro, complexidade, entregas aprovadas, retrabalho e reprovações, reutilização, qualidade final. Regras: não premiar quantidade de entregas pequenas; não comparar complexidades diferentes sem contexto; não afirmar economia sem dados reais comparáveis; não alterar os limites vigentes.

**5 · Plano de testes.** T1–T7 reescritos, cada um com objetivo específico, pré-condições, critério de aprovação, evidência diretamente relacionada, custo ou consumo previsto (estimativa) e autorização necessária. Evidências genéricas foram trocadas por evidências ligadas ao objetivo (ex.: T2 agora exige o caminho aberto e trechos citados, não prints do Grok Build). Reforçado: nenhum teste operacional sem autorização expressa do Marco.

## 4. Proteções
- `CARTAO.md`: `git diff pre-tom-dev-3-0 HEAD -- CARTAO.md` = 0 linhas; `cmp` idêntico; sha256 `c3792903…d4453d`.
- 5 aprovações, limite de 1 pedido por dia por produto, regras de revisão e publicação, xAI (contagens de nomes de fora iguais à base) e congelamento até 15/01/2027: preservados.
- Nenhum arquivo apagado ou renomeado desde a base.

## 5. Testes estáticos executados
Registro: `/workspace/tom-dev-3-0-staging/TESTES-RODADA-3-COMPLEMENTAR.txt`.
- `conferir-padrao.sh`: exit 0, "Padrão coerente: 0 pendência."
- Plano T1–T7: cada teste tem os 6 campos (contagem 1 para cada campo em cada teste).
- Proposta: seções C2, C3 e C4 presentes; 6 gatilhos contados.
- `diff -r modelos/bots ../skills-propostas`: 0 diferenças.
- GitHub `main`: `6a99f9e`; branch `homolog/tom-dev-3-0` não está no GitHub.
- Clone local `/home/box/tom-dev/padrao`: `1c6043e`, só `?? scripts/__pycache__/`.
- Skills instaladas x backup: idênticas.
- Backups: os 3 conferem com `SOMAS.txt`.

## 6. Pendências operacionais
1. Testes T1–T7 não executados (precisam de OK expresso do Marco).
2. Dependências D1–D6 da Academy.
3. Consumo real recente não medido.
4. Decisões pendentes do Marco: regras de 22/12, limite diário, exceção ao congelamento, aprovação da proposta de arquitetura.

## 7. Entregáveis e SHA-256
| Arquivo | Bytes | Linhas | SHA-256 |
| --- | --- | --- | --- |
| `/workspace/tom-dev-3-0-staging/DIFF-AJUSTES-COMPLEMENTARES-R3.patch` | 46.893 | 295 | `66f6749015c26a4fdcbd2397fc970169d49127d6978d4b3f63a92295fc48ca32` |
| `/workspace/tom-dev-3-0-staging/DIFFS-COMPLETOS.patch` (= `DIFFS-COMPLETOS-R3-COMPLEMENTAR.patch`) | 525.173 | 3.988 | `0233fe2a1fdd9b796f1b0194b6072adc891cf6f87b487dd4febb265c7ebc03a7` |

O SHA-256 deste relatório fica fora dele, porque incluí-lo mudaria o próprio hash.

**STATUS: PREPARAÇÃO ISOLADA, AGUARDANDO NOVA AUDITORIA INDEPENDENTE E DECISÃO EXPRESSA DO MARCO.**
