# Questões de Competência — Ontologia de Referência para Catalogação de Bouldering Outdoor

> Ontologia de referência em OntoUML/Tonto fundamentada na UFO.
> Fonte primária de instâncias: Croqui do Morro do Moreno, 1ª edição (Vila Velha, ES).
> Versão alinhada ao modelo final (`bouldering/`) e ao relatório (`bouldering/relatorio.md`).

## Convenções

- Cada QC pergunta **uma única coisa** (ou uma única consulta conjuntiva) e deve poder ser respondida pelos grafos de objetos instanciados com dados reais.
- **Resposta esperada** indica a *forma* da resposta.
- **Modelagem** indica a parte do modelo que responde a QC e a decisão (D1–D16 do relatório) que a sustenta.
- **Terminologia:** *bloco* é a rocha; *boulder* é a linha; *problema* é um boulder definido também por uma regra de execução ("tem que pular de x pra y", "sem usar o batente"); *saída* é o início e *virada* é o fim.

---

## Eixo 1 — Estrutura Geográfica e Mereológica

### CQ01 — Composição espacial
**Quais blocos compõem um complexo (ex.: Complexo da Jaqueira), e em que área de escalada ele fica?**

- **Resposta esperada:** lista de blocos + uma área (ex.: Morro do Moreno).
- **Modelagem:** `Complexo.blocos` (`@membership`) e `Complexo.ficaEm`. Área e complexo são `«collective»` de blocos; o bloco é membro da área diretamente e, opcionalmente, de um complexo, porque há blocos isolados (Bloco do Downhill). (D4)

### CQ02 — Bloco versus boulder
**Em que bloco está um boulder (ex.: Jaca com Mel), e que outros boulders há nesse bloco?**

- **Resposta esperada:** um bloco + lista de boulders.
- **Modelagem:** `Boulder.estaEm` (`[1]`, `const`). O bloco é objeto físico (`«kind» Bloco`); o boulder é objeto social (`«kind» Boulder`), dependente do bloco. (D1, D3)

---

## Eixo 2 — Boulder, Graduação e Ciclo de Vida

### CQ03 — Faixa de graduação
**Quais boulders de um complexo têm grau entre V3 e V5?**

- **Resposta esperada:** lista de pares (boulder, grau).
- **Modelagem:** `«quality» Grau` que caracteriza o `BoulderConsolidado`, com `valor: GrauV`. `GrauV` é um inteiro não negativo escrito com o prefixo V, numa escala aberta (já há V17); a ordem dos números permite a consulta por faixa. Projetos não têm grau de consenso. Reusa a mereologia da CQ01. (D11, D12)

### CQ04 — Grau proposto versus grau de consenso
**Qual foi o grau proposto pelo conquistador na FA de um boulder, qual é o grau de consenso atual, e eles divergem (upgrade/downgrade)?**

- **Resposta esperada:** boulder + grau proposto + grau de consenso + indicação de divergência.
- **Modelagem:** `PrimeiraAscensao.grauProposto` (grau proposto) e `Grau.valor` (grau de consenso). O `Grau` nasce na FA (`@creation nasceuEm`) com o valor proposto e muda a cada `RevisaoDeGrau` (`@change foiRevistoEm`); a divergência é o efeito acumulado das revisões (CQ16). O consenso não é calculado das sugestões. A `FichaDoBoulder.grau` diz o que cada edição do croqui afirma, e é a fonte de onde se lê o consenso de uma época. (D11)

### CQ05 — Fases do ciclo de vida
**Quais boulders de uma área ainda são projetos, e quais já estão consolidados?**

- **Resposta esperada:** duas listas (projetos / boulders consolidados).
- **Modelagem:** partição `«phase»` `Projeto` / `BoulderConsolidado` sobre `Boulder`. Um projeto pode não ter nome e pode ter grau estimado na ficha. A transição é causada pela FA (`@change foiConsolidadoPor`). (D8)

---

## Eixo 3 — Eventos Históricos e Agentes

### CQ06 — Primeira Ascensão
**Quem realizou a Primeira Ascensão (FA) de um boulder (ex.: Hereditário), e em que ano?**

- **Resposta esperada:** uma pessoa + um ano.
- **Modelagem:** `«event» PrimeiraAscensao`, com `Pessoa.realizou` e `Boulder.foiConsolidadoPor`; `ano` é atributo constante do evento. (D10)

### CQ07 — Conquistador
**Que boulders uma pessoa conquistou (fez a FA), e em que complexos eles estão?**

- **Resposta esperada:** lista de pares (boulder, complexo).
- **Modelagem:** `Conquistador` é `«historicalRole»` de `Pessoa`, derivado da participação numa `PrimeiraAscensao`. Quem abriu a linha é outro papel (`Abridor`, derivado de `«event» Abertura`), porque nem sempre é a mesma pessoa. Na escalada esportiva, "conquistador" é quem abre a via; aqui, quem faz a FA. (D9, D10)

### CQ08 — Repetições
**Quem repetiu um boulder depois da FA, e em que ano cada repetição ocorreu?**

- **Resposta esperada:** lista de pares (pessoa, ano); lista vazia se o boulder nunca foi repetido.
- **Modelagem:** `«event» Ascensao`, especializado em `PrimeiraAscensao` e `Repeticao` (disjoint, complete). `Repetidor` é `«historicalRole»`. Estilo de ascensão está fora do escopo. Restrição: um projeto não tem ascensões. (D10)

### CQ09 — Sugestões de grau nas repetições
**Que grau cada repetidor sugeriu para um boulder, e quantas repetições confirmam ou contestam o grau proposto na FA?**

- **Resposta esperada:** lista de pares (repetidor, grau sugerido) + contagem de confirmações e divergências.
- **Modelagem:** `Repeticao.grauSugerido` (`[0..1]`: o repetidor pode não sugerir) comparado a `PrimeiraAscensao.grauProposto`. (D11)

---

## Eixo 4 — Condições de Risco e Terreno

### CQ10 — Highball e base irregular
**Quais boulders de uma área são highball e caem em base irregular?**

- **Resposta esperada:** lista de boulders.
- **Modelagem:** `«subkind» Highball` de `Boulder`; `Boulder.caiEm` → `ZonaDeQueda.base = irregular`. A zona de queda é do boulder, e não do bloco. O croqui usa um único ícone para os dois; o modelo os separa porque são propriedades de coisas diferentes. (D13, D14)

---

## Eixo 5 — Topologia da Linha

### CQ11 — Travessias
**Quais boulders de um bloco são travessias, e em que sentido?**

- **Resposta esperada:** lista de pares (boulder, sentido).
- **Modelagem:** `«subkind» Travessia` com `sentido` (`esquerdaParaDireita`, `direitaParaEsquerda`). Não há partição completa: a maioria dos boulders não é travessia. (D14)

### CQ12 — Saídas e viradas compartilhadas
**Quais boulders compartilham a mesma saída ou a mesma virada?**

- **Resposta esperada:** grupos de boulders por agarra.
- **Modelagem:** `comecaEm` / `terminaEm` → `«kind» Agarra`, parte do bloco. A agarra é entidade para poder ser compartilhada. O tipo de pegada não é modelado; está na `descricao` do boulder. (D5, D6)

### CQ14 — Problemas e suas regras
**Quais problemas existem num bloco, e qual é a regra de cada um?**

- **Resposta esperada:** lista de pares (problema, regra).
- **Modelagem:** `«subkind» Problema` de `Boulder`, com `regra` constante. Critério: a regra é uma condição de execução que não decorre das agarras de saída e de virada. (D2)

### CQ15 — Boulders derivados
**Quais boulders derivam de um boulder (mesma saída, mesma virada, entrada no meio, versão SDS)?**

- **Resposta esperada:** lista de boulders.
- **Modelagem:** `Boulder.derivaDe`, irreflexiva, acíclica e restrita a boulders do mesmo bloco. (D7)

---

## Eixo 6 — Documentação

### CQ13 — Marcações no croqui
**Quais boulders estão representados numa mesma foto do croqui, e com que número cada um está marcado?**

- **Resposta esperada:** lista de pares (boulder, número).
- **Modelagem:** `«kind» FotoDoCroqui` (parte do croqui) com `«kind» Marcacao` como componentes; o número é **da marcação**, porque a numeração muda entre fotos. A cor do traçado não é modelada: codifica a faixa de grau, uma convenção gráfica da publicação. (D15)

---

## Eixo 7 — Revisões de Grau e Projetos Fechados

### CQ16 — Revisões de grau
**Que revisões o grau de consenso de um boulder sofreu, em que ano, quem as propôs, e cada uma subiu ou decotou o grau?**

- **Resposta esperada:** lista de (ano, grau anterior, grau novo, proponentes), com a indicação de upgrade ou decote; lista vazia se o grau nunca foi revisto.
- **Modelagem:** `«event» RevisaoDeGrau`, com `ano`, `grauAnterior` e `grauNovo`, ligado ao `Grau` por `@change foiRevistoEm` (`addOnly`: o passado só cresce); quem a propôs participa dela (`Pessoa.propos`, `@participation`). O caso típico é uma beta nova que leva a decotar o grau. Graus intermediários (V4/5, V4+) estão fora do escopo. (D11, D12)

### CQ17 — Projetos fechados
**Quais projetos de uma área estão fechados, e quem é o dono de cada um?**

- **Resposta esperada:** lista de pares (projeto, pessoa).
- **Modelagem:** `«relator» ReservaDeProjeto`, que medeia `«role» DonoDoProjeto` (de `Pessoa`) e `«role» ProjetoFechado` (de `Projeto`). A reserva acaba com a FA, porque o boulder deixa de ser projeto, ou quando o dono libera o projeto. (D17)

---

## Rastreabilidade com a proposta original

| QC da proposta | QCs deste documento |
|---|---|
| CQ1 (Espacial/Dificuldade) | CQ01, CQ03 |
| CQ2 (Segurança e Terreno) | CQ10 |
| CQ3 (Mecânica e Topologia) | CQ11, CQ12 |
| CQ4 (Histórico e Ciclo de Vida) | CQ05, CQ06 |
| CQ5 (Documentação Visual) | CQ12, CQ13 |
| *(novas)* | CQ02, CQ04, CQ07, CQ08, CQ09, CQ14, CQ15, CQ16, CQ17 |

## Mudanças em relação à versão anterior

- "Problema de boulder" como nome da linha foi substituído por **boulder**; **problema** passou a designar o boulder com regra de execução (nova CQ14).
- CQ11 perguntava a "direção de saída"; agora pergunta o sentido da travessia.
- CQ12 perguntava o tipo de pegada; o tipo de agarra saiu do escopo.
- CQ13 perguntava número e cor; a cor saiu do escopo.
- CQ04: o grau de consenso passou a ser o da ficha do croqui, e não um relator.
- Nova CQ15 (boulders derivados).
- CQ03 e CQ04: o grau de consenso passou a ser uma `«quality» Grau` do boulder consolidado, criada na FA e mudada por revisões, e não mais o grau da ficha; `GrauV` deixou de ser uma enumeração V0–V13 e passou a ser um inteiro não negativo, numa escala aberta.
- Nova CQ16 (revisões de grau) e nova CQ17 (projetos fechados).

## Observações

- **Fontes de instância para CQ04, CQ08, CQ09, CQ16 e CQ17:** o croqui não registra repetições, graus sugeridos, o grau proposto na FA, revisões de grau nem projetos fechados. Essas QCs dependem de especialistas, de plataformas de registro (ex.: TopClimbing) ou, para a CQ16, da comparação entre edições do croqui.
- **CQ10:** o croqui marca highball e base irregular com um único ícone gráfico, e não os distingue.
- **Dependências entre QCs:** CQ04 depende de CQ06, CQ09 e CQ16. CQ05 depende de CQ06. CQ03 e CQ07 reusam a mereologia da CQ01.
- **Critério de aceitação:** cada QC com dados na fonte é respondida por pelo menos um grafo de objetos com instâncias reais (relatório, Seção 12).
