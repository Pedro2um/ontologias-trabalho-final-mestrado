# Revisão crítica do modelo conceitual e da ontologia

**Data:** 01/12/2026 · **Apresentação:** 04/12/2026 · **Tempo útil:** cerca de 2,5 dias

## Estado (atualizado em 01/12)

| Item | Decisão | Estado |
|---|---|---|
| C1 — grafos de instanciação | 4 grafos com dados reais | **Feito** (relatório, Seção 12) |
| C2 — QCs desatualizadas | Atualizar o arquivo | **Feito** (`questoes_de_competencia.md`) |
| C3 — proposta × final | Tabela no relatório | **Feito** (relatório, Seção 6) |
| C4 — terminologia | Termo da comunidade + sinônimos + rótulos pt-br/en | **Feito** (modelo, relatório Seção 5) |
| C5 — relator que medeia documento | Trocar por `FichaDoBoulder` | **Feito** (modelo, diagramas, relatório D11/D15) |
| C6 — regra × descrição | Critério explícito | **Feito** (`Problema`, relatório D2, Grafo 2) |
| C7 — fase com condição histórica | Não escolhido | Preparar a defesa oral (abaixo) |
| C8–C15 | Não escolhidos | Defender oralmente; trabalho futuro |
| Notas do professor (01/12) | Grau como `quality` do consolidado, criada na FA e mudada por `RevisaoDeGrau`; `GrauV` inteiro não negativo, escala aberta; agarra de um único bloco (`[1..*]`, `const`); `foiCriadoEm` `[1]`; `mostra` `const`; relator `ReservaDeProjeto` | **Feito** no modelo, `.ttl`, QCs (CQ03, CQ04, novas CQ16 e CQ17), relatório (D11, D12, D17, D18, R10, R11) e explicação; **diagramas pendentes** |

---

Cada crítica foi avaliada em três eixos:

- **Validade:** a crítica procede para o escopo do trabalho, ou é um
  refinamento que um avaliador razoável não cobraria de uma ontologia de
  referência de disciplina?
- **Risco na apresentação:** qual a chance de o ponto ser questionado, e o
  quanto custa não ter resposta?
- **Esforço:** tempo estimado para corrigir modelo, diagramas e relatório.

As críticas estão em quatro grupos: **P0** (corrigir antes de 4/12), **P1**
(corrigir se der tempo, ou ter a defesa pronta), **P2** (defender oralmente e
listar como trabalho futuro) e **descartadas** (consideradas e rejeitadas).

---

## P0 — Corrigir antes da apresentação

### C1. A especificação exige grafos de instanciação, e o relatório não tem nenhum

- **Problema.** O enunciado diz: "Exemplos de instanciação devem ser
  produzidos com diagramas de grafos". Os grafos foram removidos porque usavam
  valores ilustrativos. Sem eles, falta um item obrigatório.
- **Validade:** total; é requisito do enunciado.
- **Risco:** alto.
- **Esforço:** 2 a 4 h.
- **Recomendação.** Refazer poucos grafos (3 ou 4), agora com dados reais do
  croqui, escolhidos para mostrar as decisões que diferenciam o modelo:
  1. Mereologia, incluindo o Bloco do Downhill, que fica fora de qualquer
     complexo (D4).
  2. Família de linhas do Bloco do Zumbi: saídas compartilhadas, `derivaDe` e
     problemas (D1, D5, D7).
  3. Hereditário: abertura em 2008 como projeto, FA em 2010, grau atribuído
     pela 1ª edição (D8, D9, D11).
  4. Uma foto com suas marcações (D15).

  Onde o croqui não tem o dado (repetições, sugestões de grau), dizer isso
  explicitamente em vez de inventar.

### C2. O arquivo de questões de competência está desatualizado em relação ao modelo

- **Problema.** `questoes_de_competencia.md` ainda fala de tipo de pegada,
  cor da marcação, direção de saída e "Problema de Boulder" no sentido de
  linha. O relatório já usa as QCs revisadas. Quem ler os dois verá
  contradição.
- **Validade:** total.
- **Risco:** médio.
- **Esforço:** 30 min.
- **Recomendação.** Atualizar o arquivo, ou declará-lo como versão anterior e
  apontar o relatório como versão vigente.

### C3. O trabalho se afasta da proposta e não diz por quê

- **Problema.** A proposta prometia "saída em agarra invertida", "direção de
  saída" e "marcações ... números e cores". O modelo final deixou isso de
  fora: tipologia de agarras, direção de saída e cor. As decisões estão
  justificadas no relatório (Seção 2), mas não há uma seção que compare
  proposta e entrega.
- **Validade:** total. A banca vai comparar com a proposta.
- **Risco:** médio.
- **Esforço:** 30 min.
- **Recomendação.** Acrescentar ao relatório uma tabela "Proposta × Modelo
  final" com cada mudança e o motivo. Mudar de ideia com base na fonte é um
  resultado do trabalho, desde que dito.

### C4. A terminologia mistura português e inglês sem dizer qual é a regra

- **Problema.** Os identificadores estão em português, mas `Boulder`,
  `BoulderConsolidado` e `Highball` são empréstimos do inglês, e os rótulos de
  exportação estão só em inglês (`@label:en`). Isso está certo do ponto de
  vista do domínio: a comunidade fala "boulder", "highball", "crashpad",
  "SDS", "flash", e às vezes tem também o termo em português. O problema é que
  o modelo não declara essa regra, e sinônimos que a comunidade usa não estão
  em lugar nenhum.

  O caso mais delicado: em escalada esportiva, **"conquistar uma via"
  significa abri-la** (equipar e propor), enquanto no croqui e no modelo
  **"Conquistador" é quem fez a FA**, e quem abre é o `Abridor`. Um avaliador
  que escala vai perguntar isso.
- **Validade:** alta. É exatamente o tipo de ambiguidade que uma ontologia de
  referência deveria desfazer.
- **Risco:** médio a alto.
- **Esforço:** 1 h.
- **Recomendação.**
  - Declarar a regra: o identificador é o termo que a comunidade
    brasileira usa, empréstimo ou não.
  - Acrescentar `@label:pt-br` a cada classe, ao lado do `@label:en`.
  - Registrar os sinônimos na documentação de cada classe (`///`): Abertura
    ("abrir a linha"); Conquistador ("FA", "quem encadenou primeiro");
    Projeto ("proj"); BoulderConsolidado ("boulder", "linha mandada");
    ZonaDeQueda ("base", "landing").
  - Um glossário na Seção 5 do relatório com termo, sinônimos, termo em
    inglês e classe.

---

## P1 — Corrigir se der tempo, ou ter a defesa pronta

### C5. `AtribuicaoDeGrau` é um relator que medeia um documento

- **Problema.** Na UFO, um relator é fundado numa relação entre entidades
  (tipicamente agentes): um emprego, um casamento, um compromisso. Aqui o
  relator medeia um boulder e um croqui, que é um objeto de informação. A
  pergunta previsível da banca (a disciplina é do grupo que mantém a OntoUML)
  é: *"que relação social funda esse relator?"*. Não há boa resposta: o croqui
  não se compromete com nada; ele **afirma** algo.
- **Validade:** alta. É o ponto ontologicamente mais fraco do modelo.
- **Risco:** alto, se questionado.
- **Esforço:** 1,5 a 2 h, incluindo diagramas e relatório.
- **Duas correções possíveis:**
  - **(a) Ficha do croqui (recomendada).** Trocar o relator por `kind
    FichaDoBoulder`, componente do `Croqui`: o bloco de texto "Nome - Grau /
    descrição / (FA, ano)". A ficha `descreve` um boulder e tem `grau`.
    - Ganho 1: é o que o croqui realmente contém, um objeto de informação
      que é parte de outro objeto de informação.
    - Ganho 2: o histórico entre edições continua (cada edição tem suas
      fichas).
    - Ganho 3: abre espaço para o crédito de FA "afirmado pelo croqui", com
      as incertezas "(FA?, ANO?)".
  - **(b) Manter o relator, mediando um agente.** O relator passa a mediar o
    boulder e o editor do croqui (por exemplo, a Toca Escalada, como
    organização), e o croqui é a publicação desse ato. Preserva mais do
    modelo, mas acrescenta `Organizacao` e é mais difícil de explicar.
- **Defesa, se não der tempo:** "a atribuição é um ato social de graduação,
  cujo veículo é o croqui; reconhecemos que o correto seria mediar o agente
  editor ou tratar como objeto de informação, e isso está nos trabalhos
  futuros."

### C6. A fronteira entre `regra` (do Problema) e `descricao` (do Boulder) é difusa

- **Problema.** "Sem usar o batente" é regra; "segue para a esquerda e vira
  por um batente" é descrição. Mas "mesma saída do Bote na Quina, porém
  segue..." é o quê? Sem um critério, dois catalogadores classificariam a
  mesma linha de formas diferentes. Isso enfraquece a decisão D2 justamente
  onde vocês corrigiram a terminologia.
- **Validade:** alta. O critério é o que torna `Problema` um conceito, e não
  um rótulo.
- **Risco:** médio.
- **Esforço:** 20 min, só documentação.
- **Recomendação.** Escrever o critério na documentação de `Problema` e no
  relatório: *a regra é uma condição de execução que não decorre das agarras
  de saída e de virada, ou seja, uma restrição (agarra proibida) ou uma
  obrigação (movimento imposto). Se as agarras de saída e de virada bastam
  para definir a linha, é só boulder.*

### C7. "Consolidado" é uma condição histórica modelada como fase

- **Problema.** Uma `phase` deveria valer por uma condição intrínseca, como
  idade ou estado. "Consolidado" vale porque um evento aconteceu (a FA), o que
  se parece mais com um papel histórico. Um avaliador rigoroso pode apontar
  isso.
- **Validade:** parcial. Há uma defesa boa: no domínio, um consolidado pode
  **voltar** a ser projeto quando uma agarra quebra e ninguém encadenou a
  linha nova. Logo, a condição não é puramente histórica, e a partição de
  fases é adequada. O validador do Tonto aceita o modelo sem aviso.
- **Risco:** baixo a médio.
- **Esforço:** 0 h no modelo; 15 min para pôr a defesa no relatório.
- **Recomendação.** Manter, e escrever a defesa (quebra de agarra) na decisão
  D8.

  Atenção: essa defesa tem uma consequência. Se a linha pode mudar quando uma
  agarra quebra, as associações `const` de `comecaEm` e `terminaEm` dizem que
  ela não muda. A leitura coerente é: **a agarra quebrar gera uma nova linha**,
  que deriva da anterior (`derivaDe`) e nasce como projeto. Dizer isso
  explicitamente fecha as duas pontas.

### C8. A virada como `Agarra` é forçada

- **Problema.** Muitas linhas "viram reto" por cima do bloco. A virada é uma
  região da borda, não uma agarra. Chamar o topo do bloco de agarra é
  estranho para quem escala.
- **Validade:** parcial. A documentação de `Agarra` já inclui "a borda por
  onde se vira", mas o nome continua estranho.
- **Risco:** baixo.
- **Esforço:** 30 min (renomear para algo como `PontoDoBloco`, com "agarra" e
  "borda" como exemplos) ou 5 min (só documentar melhor).
- **Recomendação.** Só documentar, a menos que a banca pergunte.

### C9. Exigir agarras e zona de queda torna o modelo caro de instanciar

- **Problema.** Para registrar um boulder é preciso criar ao menos uma agarra
  de saída, uma de virada e uma zona de queda (multiplicidades mínimas 1). Uma
  plataforma que quisesse usar a ontologia teria de inventar indivíduos
  genéricos para a maioria das linhas.
- **Validade:** parcial. As multiplicidades são verdadeiras no domínio (toda
  linha começa e termina em algum lugar), e o AGENTS do Tonto recomenda não
  usar `[0..1]` para "não sabemos". Mas vale a pena dizer na apresentação que
  isso é uma ontologia de referência, e não um esquema de banco.
- **Risco:** baixo.
- **Esforço:** 0 h.
- **Recomendação.** Defender oralmente: ontologia de referência
  (verdade do domínio) × ontologia operacional (esquema prático). Isso também
  mostra que vocês entendem a diferença.

---

## P2 — Defender e listar como trabalho futuro

### C10. `Boulder` como `kind` (objeto funcional) para um objeto social

A OntoUML não tem estereótipo para objeto social. `kind` é o uso consolidado
(por exemplo, em ontologias jurídicas, para contratos e normas). Defensável;
não mexer.

### C11. As associações sem estereótipo (`estaEm`, `comecaEm`, `caiEm`, `cobre`, `mostra`, `representa`)

Nenhum dos 23 estereótipos de associação da OntoUML cobre dependência de
objeto social, localização ou representação. Defensável. Trabalho futuro:
discutir se `representa` deveria ser um relator de representação (UFO-C).

### C12. `derivaDe` agrupa relações diferentes

"Mesma saída", "entra no meio", "versão SDS" e "nasceu de agarra quebrada"
são relações distintas. Uma única relação basta para a CQ15. Trabalho futuro:
especializar em `variante`, `linkUp` e `sucessora`.

### C13. Restrições de integridade só em prosa

As nove restrições (R1–R9) estão em português. Trabalho futuro: OCL ou SHACL.
A exportação `--snapshot` do Tonto já gera formas SHACL para limites e
disjunções, o que pode ser citado.

### C14. Nenhuma das QCs foi respondida por máquina

O modelo foi validado sintática e ontologicamente pelo Tonto, mas nenhuma QC
foi executada sobre dados. Os grafos de C1 resolvem isso para a apresentação.
Um grafo RDF com gUFO e consultas SPARQL seria o passo seguinte. Não fazer
agora.

### C15. Escala V apenas

No Brasil também circula a escala Fontainebleau. Fora do escopo declarado;
basta dizer.

---

## Críticas consideradas e descartadas

| Crítica | Por que foi descartada |
|---|---|
| "Área deveria ser um `kind` geográfico, e não um coletivo" | Para o escopo (catalogação de boulders), o que importa da área são os blocos que ela reúne. O Morro como acidente geográfico, com trilhas e vias esportivas, está fora do escopo. |
| "Highball deveria ser derivado da altura em metros" | Nem o croqui nem a comunidade medem altura; highball é um julgamento categórico. Modelar a altura criaria um dado que ninguém tem. |
| "Faltam crux, beta, crashpad, spotter, estilo de ascensão" | São conceitos reais, mas nenhuma QC os consulta. Acrescentá-los a três dias da apresentação aumenta a superfície de questionamento sem ganho. |
| "`Escalador` como papel histórico exclui quem escala sem ascensão registrada" | No escopo (catalogação de ascensões), "escalador" é quem tem ascensão. A acepção cotidiana ("pessoa que pratica escalada") não é consultada por nenhuma QC. |
| "Os anos deveriam ser datas" | O croqui e a memória da comunidade guardam anos. Uma data completa seria precisão falsa. |
| "O namespace `example.org` é provisório" | É verdade, e só importa para publicação. Basta trocar se houver um IRI definitivo. |

---

## Plano sugerido até 04/12

| Quando | O quê | Itens |
|---|---|---|
| 01/12 (hoje) | Decidir as questões abertas | C1, C4, C5 |
| 02/12 | Terminologia, glossário, critério de problema, defesa da fase, tabela proposta × final | C3, C4, C6, C7 |
| 02/12 | Correção de `AtribuicaoDeGrau`, se escolhida; regenerar diagramas | C5 |
| 03/12 | Grafos de instanciação com dados reais; atualizar QCs; revisão final do relatório | C1, C2 |
| 03/12 (noite) | Ensaio: preparar respostas para C7–C12 | — |

**Total estimado:** 7 a 10 h de trabalho, cabendo em dois dias com folga para
o ensaio.
