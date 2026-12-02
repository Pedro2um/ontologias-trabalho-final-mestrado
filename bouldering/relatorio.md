# Uma Ontologia de Referência para Catalogação de Bouldering Outdoor

**Disciplina:** Ontologias e Grafos de Conhecimento — PPGI/UFES
**Autores:** Pedro Igor Gomes de Morais, Matheus Saick De Martin
**Modalidade:** Opção 1 — ontologia de referência em Tonto (OntoUML), fundamentada na UFO

**Artefatos**

| Arquivo | Conteúdo |
|---|---|
| `bouldering.tonto` | Arquivo da ontologia `bouldering`: cabeçalho e lista de pacotes |
| `geografia.tonto` | Pacote `geografia`: área, complexo, bloco, agarra, zona de queda |
| `linha.tonto` | Pacote `linha`: boulder, fases, problema, travessia, highball, grau |
| `historico.tonto` | Pacote `historico`: pessoas, abertura, ascensões, papéis históricos |
| `documentacao.tonto` | Pacote `documentacao`: croqui, fichas, fotos, marcações |
| `bouldering.ttl` | Exportação gUFO (OWL/Turtle), com rótulos em português e inglês |
| `diagramas/*.svg` | Diagramas gerados do modelo com `tonto-view` |
| `explicacao_ontologia.md` | A ontologia explicada passo a passo |
| `revisao_critica.md` | Revisão crítica e plano de correções |

---

## 1. Introdução e método

Esta ontologia de referência conceitualiza a catalogação de escalada em bloco
(bouldering) outdoor. Foi escrita na linguagem textual **Tonto**, na extensão de
Tonto para o VS Code, e validada com o verificador da linguagem (`tonto check`),
que aplica as restrições da UFO e da OntoUML: estereótipos compatíveis com a
natureza das instâncias, taxonomia permitida, parthood, eventos e relações
derivadas.

O método teve cinco etapas:

1. Definição do escopo e das questões de competência (QCs) a partir da proposta.
2. Leitura do Croqui do Morro do Moreno para levantar os conceitos que a
   comunidade usa e como os usa.
3. Para cada conceito, uma decisão de modelagem explícita, com a justificativa
   e a alternativa descartada (Seção 8).
4. Escrita do modelo em Tonto, com reuso dos padrões de modelagem da UFO
   (`tonto patterns`), e validação iterativa.
5. Instanciação com dados reais do croqui em grafos de objetos (Seção 12).

O croqui é tratado como **fonte de conceitos**, e não como especificação a ser
reproduzida um para um. Por ser um texto em linguagem natural, escrito por
várias mãos, ele tem contradições (o mesmo boulder com dois graus em páginas
diferentes, numeração que muda entre fotos, anos de primeira ascensão que
divergem do texto histórico) e erros de digitação. A ontologia não reproduz
esses acidentes: fixa os conceitos de modo coerente, e as contradições passam
a ser detectáveis como dados que violam o modelo.

## 2. Escopo

A ontologia cobre:

- **Estrutura geográfica e mereológica:** área de escalada (Morro do Moreno),
  complexo (Complexo da Jaqueira), bloco (Bloco da Jaqueira) e suas agarras.
- **A linha de escalada:**
  - o boulder, como linha estabelecida sobre um bloco e distinta dele;
  - o problema, como boulder definido também por uma regra de execução;
  - o ciclo de vida (projeto ou consolidado);
  - travessia e highball;
  - saída e virada;
  - a derivação de um boulder a partir de outro;
  - a descrição de como fazê-lo;
  - o grau na escala V.
- **Risco e terreno:** highball e a zona de queda com sua condição de base.
- **História:**
  - a abertura do boulder, a primeira ascensão (FA) e as repetições;
  - o grau proposto e os graus sugeridos;
  - os papéis históricos de escalador, conquistador, repetidor e abridor.
- **Documentação:** o croqui e suas edições, as fichas de cada boulder (com o
  grau que a edição dá), as fotos e as marcações numeradas.

**Fora do escopo**, por decisão:

- **Tipologia de agarras** (reglete, batente, invertida etc.). Os nomes de
  agarra misturam forma com maneira de usar e variam entre regiões; o que a
  catalogação precisa saber sobre a pegada está na descrição do boulder.
- **Cor das marcações.** No croqui, a cor codifica a faixa de grau. É uma
  convenção gráfica de uma publicação, e não um conceito do domínio.
- **Graus intermediários** (V4/5, V4+). Expressam a incerteza da comunidade
  enquanto o grau não se assenta: outros escaladores descobrem betas novas e
  o grau acaba decotado. O modelo registra só graus inteiros da escala V;
  a mudança de consenso é uma revisão de grau, e não um valor intermediário.
- **Estilo da ascensão** (flash, à vista, após trabalho), outras escalas de
  graduação, avaliação de qualidade por estrelas, acesso, trilhas e regras de
  conduta.

## 3. Potenciais usos e usuários

| Usuário | Uso |
|---|---|
| Desenvolvedores de plataformas esportivas (evoluções do TopClimbing, Toca Ranking, 27 Crags) | Especificação conceitual para bancos de dados, APIs e grafos de conhecimento de guias digitais e de registro de ascensões. A exportação gUFO (`bouldering.ttl`) é ponto de partida para um grafo em RDF. |
| Escaladores locais e visitantes | Critérios de busca para planejar sessões: grau, complexo, travessias, problemas, highballs e bases irregulares. |
| Conquistadores e mantenedores de áreas | Vocabulário comum para novos croquis; preservação do histórico de aberturas e primeiras ascensões no Espírito Santo; acompanhamento de projetos e de revisões de grau entre edições. |
| Editores de croquis | Um modelo contra o qual verificar o próprio croqui: boulders consolidados sem FA, numeração conflitante, graus diferentes para o mesmo boulder na mesma edição. |

## 4. Fontes

**Fonte documental primária.** Croqui do Morro do Moreno, 1ª edição (Toca
Escalada, 2025), 79 páginas: legenda, cinco complexos e cerca de vinte blocos,
fotos anotadas, 120 boulders e 27 projetos. Cada boulder tem nome, grau,
descrição e crédito de primeira ascensão. Há também relatos históricos.

**Especialistas de domínio.** Escaladores locais da comunidade capixaba,
conquistadores de blocos no Morro do Moreno, mantenedores de sistemas de
escalada (André, fundador do TopClimbing) e a prática dos próprios autores. Os
relatos de Oswaldo Baldin, Caio Afeto e Anderson Coelho no croqui foram usados
para distinguir abertura de primeira ascensão.

**Elementos reusados.**

| Elemento | Origem | Uso |
|---|---|---|
| UFO-A: sortais, fases, coletivos, componentes | Guizzardi (2005) | Estrutura geográfica, boulder, croqui |
| UFO-B: eventos, participação, criação, mudança | Guizzardi et al. (2013) | Abertura e ascensões |
| UFO-C: objetos sociais e de informação | Guizzardi, Falbo & Guizzardi (2008) | Boulder, croqui, fichas, marcações |
| Papéis históricos | Guizzardi et al. (2018) | Escalador, Conquistador, Repetidor, Abridor |
| gUFO | Almeida et al. (2019) | Exportação OWL |
| Padrões de Tonto | `tonto patterns` | `phase-partition`, `member-parthood`, `component-parthood`, `event-participation`, `creation-termination`, `historical-role-derived` |
| Escala V (Hueco) | Convenção da comunidade | `GrauV` |

## 5. Terminologia

**Regra adotada:** cada classe se chama pelo termo que a comunidade
brasileira de escalada usa, seja ele português ou emprestado do inglês
(`Boulder`, `Highball`). Os sinônimos correntes estão na documentação de cada
classe (`///`). Cada classe tem rótulo em português (`@label:pt-br`) e em
inglês (`@label:en`), e ambos vão para a exportação gUFO.

| Classe | Termo e sinônimos na comunidade | Termo em inglês | Atenção |
|---|---|---|---|
| `AreaDeEscalada` | área, pico | climbing area | |
| `Complexo` | complexo, setor | sector | |
| `Bloco` | bloco, pedra | boulder | Em inglês, "boulder" é a rocha; aqui, sempre "bloco". |
| `Agarra` | agarra, pegada; a borda da virada | hold | |
| `ZonaDeQueda` | base, landing | landing | |
| `Boulder` | boulder, linha | boulder problem | Em inglês, "problem" é qualquer linha. |
| `Problema` | problema | (sem equivalente exato) | Linha com regra de execução; ver D2. |
| `Projeto` | projeto, proj | project | |
| `BoulderConsolidado` | boulder encadenado, mandado | established boulder | |
| `Travessia` | travessia | traverse | |
| `Highball` | highball | highball | |
| `Abertura` | abrir a linha | line opening | Não se chama "conquista" (ver Conquistador). |
| `Ascensao` | encadenar, mandar | send, ascent | |
| `PrimeiraAscensao` | FA, primeira ascensão | first ascent | |
| `Repeticao` | repetição | repeat | |
| `Conquistador` | quem fez a FA | first ascensionist | Na escalada esportiva, "conquistador" é quem **abre** a via; no bouldering e aqui, quem faz a FA. Quem abre é o `Abridor`. |
| `Croqui` | croqui, guia | topo, guidebook | |
| `FichaDoBoulder` | ficha | topo entry | |
| `Marcacao` | traçado | line marking | |

| Termo da descrição | Significado |
|---|---|
| Saída | O início do boulder (`comecaEm`) |
| Virada | O fim, onde se sai por cima do bloco (`terminaEm`) |
| SDS | *Sit-down start*, saída sentada; em geral, um boulder que deriva de outro (`derivaDe`) |
| Beta | O jeito de fazer um boulder: a sequência de movimentos e de agarras. Uma beta nova pode tornar o boulder mais fácil e levar a decotar o grau |
| Decotar | Descer o grau de um boulder (*downgrade*) |

## 6. Proposta × modelo final

| Na proposta | No modelo final | Por quê |
|---|---|---|
| "Problema de boulder" como nome da linha | `Boulder` (a linha) e `Problema` (a linha com regra de execução) | Na comunidade, problema é um boulder com jeito obrigatório de fazer; usar o termo para toda linha misturaria dois conceitos. |
| Mereologia área ⊃ complexo ⊃ bloco | Bloco membro da área; complexo opcional | Há blocos fora de qualquer complexo (Bloco do Downhill). |
| Mecânica: "saída em agarra invertida" (tipo de agarra) | `Agarra` sem tipo; a pegada fica na descrição | A tipologia de agarras mistura forma com maneira de usar e varia entre regiões. |
| "Direção de saída" | Removida; `Travessia.sentido`; virada como agarras de fim | O croqui descreve viradas como "reto", "na outra face", "na aresta": não é um conjunto fechado. |
| Pontos de início e fim | `Agarra`, compartilhável entre boulders | Mantido e fortalecido: é o que permite "mesma saída de". |
| Highball / base irregular | `Highball` (do boulder) e `ZonaDeQueda.base` (do terreno) | O croqui usa um único ícone, mas são propriedades de coisas diferentes. |
| FA ligando escalador, problema e ano | `Abertura`, `PrimeiraAscensao`, `Repeticao`; papéis históricos | Quem abre nem sempre encadena; repetições e graus sugeridos são necessários para as QCs de grau. |
| Graduação V0–V13 | `GrauV` inteiro não negativo, escala aberta; `Grau` como qualidade do boulder consolidado, criada na FA e mudada por `RevisaoDeGrau`; grau proposto, sugerido e da ficha | O grau é uma avaliação social, que muda; a escala V não tem topo (já há V17). |
| Representação visual com números e cores | `Marcacao` com número; sem cor | A cor codifica a faixa de grau: é convenção gráfica, e não conceito. |
| Fases projeto / consolidado | Mantido | |
| Visual Paradigm para os diagramas | Diagramas gerados do modelo Tonto com `tonto-view` | O enunciado prefere a extensão de Tonto; o diagrama nunca diverge do modelo. |
| (não havia) | `FichaDoBoulder`, `derivaDe`, apelidos de pessoas | Surgiram da leitura do croqui. |
| (não havia) | `ReservaDeProjeto`, com `DonoDoProjeto` e `ProjetoFechado` | O projeto fechado é uma norma da comunidade que liga uma pessoa a um projeto. |

## 7. Questões de competência

As QCs estão em `questoes_de_competencia.md`, já alinhadas a este relatório. O
caminho no modelo que responde cada uma:

| QC | Pergunta | Caminho no modelo |
|---|---|---|
| CQ01 | Quais blocos compõem um complexo, e em que área ele fica? | `Complexo.blocos`; `Complexo.ficaEm` |
| CQ02 | Em que bloco está um boulder, e que outros boulders há nesse bloco? | `Boulder.estaEm` e seu inverso |
| CQ03 | Quais boulders de um complexo têm grau entre V3 e V5? | `blocos` → `estaEm`⁻¹ → `Grau` (caracteriza o `BoulderConsolidado`) → `valor` |
| CQ04 | Qual o grau proposto na FA, qual o grau de consenso, e eles divergem? | `foiConsolidadoPor` → `grauProposto`; `Grau.valor` |
| CQ05 | Quais boulders de uma área ainda são projetos, e quais estão consolidados? | Fases `Projeto` / `BoulderConsolidado` |
| CQ06 | Quem fez a FA de um boulder, e em que ano? | `foiConsolidadoPor` → `realizou`⁻¹; `Ascensao.ano` |
| CQ07 | Que boulders uma pessoa conquistou, e em que complexos estão? | `realizou` (FA) → `foiEscaladoEm`⁻¹ → `estaEm` → `blocos`⁻¹ |
| CQ08 | Quem repetiu um boulder, e em que ano? | `foiEscaladoEm` restrito a `Repeticao`; `realizou`⁻¹; `ano` |
| CQ09 | Que grau cada repetidor sugeriu, e quantas repetições confirmam ou contestam o grau proposto? | `Repeticao.grauSugerido` comparado a `PrimeiraAscensao.grauProposto` |
| CQ10 | Quais boulders de uma área são highball e caem em base irregular? | `Highball`; `caiEm` → `ZonaDeQueda.base = irregular` |
| CQ11 | Quais boulders de um bloco são travessias, e em que sentido? | `Travessia.sentido` |
| CQ12 | Quais boulders compartilham a mesma saída ou a mesma virada? | `comecaEm` / `terminaEm` agrupados por `Agarra` |
| CQ13 | Quais boulders estão numa mesma foto do croqui, e com que número? | `FotoDoCroqui.marcacoes` → `numero`, `representa` |
| CQ14 | Quais problemas existem num bloco, e qual a regra de cada um? | `Problema.regra`; `estaEm` |
| CQ15 | Quais boulders derivam de um boulder? | `derivaDe` |
| CQ16 | Que revisões o grau de um boulder sofreu, em que ano, quem as propôs, e cada uma subiu ou decotou o grau? | `Grau.foiRevistoEm` → `RevisaoDeGrau.ano`, `grauAnterior`, `grauNovo`; `propos`⁻¹ |
| CQ17 | Quais projetos de uma área estão fechados, e quem é o dono de cada um? | `ProjetoFechado` → `ReservaDeProjeto` → `DonoDoProjeto` |

Dependências: CQ04 depende de CQ06 e CQ09; CQ05 depende de CQ06; CQ03 e CQ07
reusam a mereologia de CQ01. CQ08 e CQ09 dependem de dados que o croqui não
traz (repetições e graus sugeridos), que teriam de vir de especialistas ou de
plataformas de registro como o TopClimbing.

## 8. Decisões de modelagem

Cada decisão diz o que foi escolhido, por quê e o que foi descartado.
`explicacao_ontologia.md` desenvolve cada uma passo a passo.

**D1 — Bloco, boulder e problema são três coisas.**
O bloco é um objeto físico (`kind Bloco`). O boulder é um objeto social: uma
linha convencionada pela comunidade sobre um bloco (`kind Boulder`). O problema
é um boulder definido também por uma regra de execução (`subkind Problema`).
*Por quê:* um bloco tem muitos boulders (o Bloco do Zumbi tem nove); um boulder
tem propriedades que a rocha não tem (grau, primeira ascensão, fase); e dois
boulders podem percorrer a mesma rocha e diferir só pela regra. *Descartado:*
boulder como atributo ou parte do bloco, que não comporta grau nem história
próprios.

**D2 — Problema é um subtipo rígido de boulder, com critério explícito.**
*Critério:* a regra é uma condição de execução que **não decorre das agarras
de saída e de virada**. Pode ser:

- uma obrigação: "tem que pular da agarra x para a y", "dá um bote na borda";
- uma restrição: "sem usar o batente".

Se as agarras de saída e de virada bastam para definir a linha, ela é só um
boulder, mesmo que o croqui a chame de problema. *Por quê subtipo rígido:* a
regra faz parte da identidade da linha (o mesmo percurso sem a regra é outro
boulder), por isso `Problema` é `subkind`, e não `phase` ou `role`, e `regra` é
`const`. *Descartado:* um booleano "é problema", que não diz qual é a regra; e
uma regra estruturada (agarras proibidas, movimentos obrigatórios), que fica
como extensão.

**D3 — O boulder depende do bloco e não muda de bloco.**
`estaEm` tem multiplicidade `[1]` e é `const`. A associação não tem
estereótipo: não é material (nenhum relator a funda) nem parthood (a linha não
é parte da rocha).

**D4 — Área e complexo são coletivos de blocos; o bloco pertence à área
diretamente.**
Os blocos são membros da área (`[1]`) e, opcionalmente, de um complexo
(`[0..1]`). Um complexo tem pelo menos dois blocos e fica em uma área
(`ficaEm`). *Por quê:* membros de um complexo não têm papéis distintos, então
a relação é de membro e não de componente; e há blocos fora de qualquer
complexo (Bloco do Downhill), que mesmo assim estão na área. *Descartado:* a
cadeia área ⊃ complexo ⊃ bloco, que deixaria blocos isolados fora da área. O
complexo é conceitualmente uma subcoleção da área, mas Tonto só admite uma
subcoleção de cada tipo por coletivo; por isso a ligação é a associação
`ficaEm`, com a restrição R1.

**D5 — Saída e virada são agarras, e não texto.**
`comecaEm` e `terminaEm` apontam para `Agarra`, parte do bloco. *Por quê:* o
croqui descreve boa parte dos boulders em relação a outros ("mesma saída do
Bote na Quina", "vira no Jaca com Mel"); com agarras como entidades, isso vira
consulta (CQ12). A agarra **não tem tipo**: o modelo diz *onde* a linha começa
e termina, e a descrição diz *como*. Uma agarra pode ter nome próprio ("o
Jorge").

**D6 — A descrição é a instrução de como fazer o boulder.**
`Boulder.descricao` é texto livre ("saída em invertida e vira no Jaca com
Mel"). *Por quê:* é a informação que o escalador usa, e estruturá-la por
completo exigiria uma ontologia de movimento, fora do escopo. O que é
estruturado (agarras, derivação, regra, travessia) é o que as QCs consultam.

**D7 — Derivação entre boulders.**
`derivaDe` liga um boulder àquele a partir do qual é definido: mesma saída,
mesma virada, entrada no meio do outro, ou versão com outra saída (Adamantium
SDS a partir de Adamantium). *Por quê:* é como a comunidade organiza as linhas
de um bloco, e responde à CQ15.

**D8 — Ciclo de vida como partição de fases, mudado pela FA.**
`Projeto` e `BoulderConsolidado` são fases disjuntas e completas de `Boulder`.
A primeira ascensão é o evento que muda a fase (`@change foiConsolidadoPor`).
*Por quê:* um projeto já é a mesma linha que será consolidada (tem nome,
descrição e às vezes grau estimado); só sua condição muda.

**D9 — Abertura e primeira ascensão são eventos distintos.**
`Abertura` cria o boulder (`@creation`); `PrimeiraAscensao` o consolida. *Por
quê:* quem identifica e limpa a linha nem sempre é quem a encadena, e nem no
mesmo ano. O Hereditário já era projeto de Caio Afeto em 2008 e teve a FA em
2010.

**D10 — Ascensões são eventos; os papéis de quem escala são históricos.**
`Ascensao` se divide, de modo disjunto e completo, em `PrimeiraAscensao` e
`Repeticao`. `Escalador`, `Conquistador`, `Repetidor` e `Abridor` são
`historicalRole`s derivados da participação nesses eventos. *Por quê:* ter
feito uma FA nunca deixa de ter acontecido, enquanto um `role` dependeria de um
relator que pode deixar de existir. As participações partem do tipo rígido
`Pessoa`, e não dos papéis, pelo mesmo motivo.

**D11 — O grau do boulder é uma qualidade; os outros graus ficam onde nascem.**

- `Grau` (`quality`) caracteriza o `BoulderConsolidado`: é o grau de consenso.
  Nasce na FA (`@creation nasceuEm`), com o valor que o conquistador propôs, e
  muda em cada `RevisaoDeGrau` (`@change foiRevistoEm`), que tem o ano, o
  grau anterior e o novo, e de que participam as pessoas que a propuseram
  (`@participation propos`). O caso típico de revisão é uma beta nova, um
  jeito mais fácil de fazer o boulder, que leva a decotar o grau; quem a achou
  propõe a revisão.
- `PrimeiraAscensao.grauProposto`: o grau que o conquistador propõe ao
  encadenar.
- `Repeticao.grauSugerido`: opcional, porque o repetidor pode não sugerir grau.
  Uma sugestão não muda o consenso.
- `FichaDoBoulder.grau`: o que uma edição de croqui afirma sobre o grau. Para
  um consolidado, reporta o consenso da época; para um projeto, uma estimativa
  ("possível V8"), ou nenhum.

*Por quê:* o grau não é qualidade da rocha, e sim do boulder, a linha: uma
avaliação social, que só existe depois da FA e muda de valor sem deixar de ser
o mesmo grau. É uma qualidade **não perceptível** na classificação do OntoUML 1
(ninguém vê um V5 na rocha), mas não nominal, porque os valores têm ordem; o
OntoUML 2 e o Tonto têm um único estereótipo, `quality`, e a classificação fica
na documentação. As revisões são eventos, então o histórico do consenso fica
nelas; cada edição de croqui tem suas fichas, então a 2ª edição não apaga a 1ª.
*Descartado:*

- Grau como atributo do boulder: perderia o evento que o cria e os que o
  mudam.
- A repetição como evento que muda o grau: uma repetição isolada quase nunca
  muda o consenso; o que ela traz é uma sugestão.
- Grau de consenso calculado das sugestões: exigiria uma regra de agregação
  que a comunidade não usa.
- Grau de consenso lido só da ficha (versão anterior deste modelo): confundia
  o que um croqui afirma numa edição com o que a comunidade aceita.
- Um relator entre boulder e croqui (versão anterior deste modelo): um relator
  é fundado numa relação social entre entidades, e o croqui não se compromete
  com nada; ele **afirma** algo. O que o croqui contém é uma ficha, um objeto
  de informação.
- Graus intermediários (V4/5, V4+): fora do escopo (Seção 2).
- A participação na revisão a partir de `Escalador`: quem propõe pode não ter
  escalado o boulder (o editor de um croqui que publica um decote já aceito).
  Parte de `Pessoa`, como as demais participações (D10). Um papel histórico
  `Revisor` não foi criado, porque nenhuma QC pergunta por ele.
- A revisão causada pela repetição em que a beta foi achada: na UFO-B, um
  evento não causa outro diretamente; a cadeia passa por uma situação (a beta
  mais fácil passa a ser conhecida), que dispara a revisão (`@triggering`).
  Fica como trabalho futuro.

**D12 — `GrauV` é um inteiro não negativo, numa escala aberta.**
`GrauV` é um `datatype` com um campo `numero`, escrito com o prefixo V (V0, V1,
V2...). *Por quê:* a escala V não tem topo: o boulder mais difícil hoje é V17,
e já se propõe V18. A ordem dos números permite consultas por faixa (CQ03) e a
comparação entre graus (CQ04, CQ09, CQ16). O grau começa em V0, por isso é não
negativo, e não positivo. Tonto não tem tipo inteiro (`number` aceita
decimais), então a restrição está em R10. *Descartado:* a enumeração V0–V13
(versão anterior deste modelo), que tornaria inexprimíveis os graus acima de
V13.

**D13 — A zona de queda é do boulder, e não do bloco.**
`caiEm` liga cada boulder à sua zona de queda, que tem a condição da base.
*Por quê:* boulders do mesmo bloco podem cair em terrenos diferentes, e
boulders vizinhos podem compartilhar a mesma zona.

**D14 — Highball e travessia são subtipos rígidos de boulder.**
Ambos são características permanentes da linha. Não formam partição completa:
a maioria dos boulders não é travessia (há diagonais, tetos e linhas
verticais), e o modelo não força uma classificação que a comunidade não faz. A
travessia tem `sentido`. *Descartado:* highball como qualidade derivada da
altura em metros, que nem o croqui nem a comunidade medem. O croqui usa um
único ícone para "highball/base irregular"; o modelo separa os dois, porque
são propriedades de coisas diferentes (do boulder e da zona de queda).

**D15 — O croqui tem fichas e fotos; o número é da marcação.**
`Croqui` tem como componentes as `FichaDoBoulder` (uma por boulder descrito) e
as `FotoDoCroqui`, cujas `Marcacao` têm um número e representam um boulder.
*Por quê:* a numeração é um artifício gráfico de cada página e muda entre
fotos. A cor da marcação não é modelada.

**D16 — Pessoas têm apelidos.**
`Pessoa.apelidos` (`[*]`). *Por quê:* o croqui credita a mesma pessoa ora pelo
nome, ora pelo apelido ("Treme Treme" é Gabriel Rezende); sem isso, uma pessoa
vira duas.

**D17 — O projeto fechado é um relator.**
`ReservaDeProjeto` medeia um `DonoDoProjeto` (`role` de `Pessoa`) e um
`ProjetoFechado` (`role` de `Projeto`). *Por quê:* a comunidade reconhece que
só o dono tenta um projeto fechado até a FA ou até liberá-lo. A reserva liga
duas entidades, começa e acaba, e enquanto existe faz de uma a dona e da outra
um projeto fechado: é o que um relator é. Cada reserva tem um dono e um
projeto, que não mudam (`const`); se outra pessoa assume o projeto, é outra
reserva. Como `ProjetoFechado` especializa `Projeto`, a FA, que leva o boulder
a `BoulderConsolidado`, encerra a reserva sem regra adicional. *Descartado:* um
atributo `fechado` no projeto, que perderia quem é o dono e o início e o fim da
reserva.

**D18 — A agarra é de um único bloco, para sempre.**
`Bloco.agarras` é `(const) [1] <>-- [1..*]`: um bloco tem uma ou mais agarras
modeladas, e cada agarra é parte de exatamente um bloco, do qual nunca muda.
*Por quê:* uma agarra é rocha do bloco. Um bloco com uma única agarra modelada
não viola a suplementação fraca: as agarras não esgotam as partes do bloco (a
rocha, as faces), que estão fora do escopo.

## 9. Descrição do modelo

A ontologia `bouldering` tem um arquivo de ontologia e quatro pacotes:
`geografia`; `linha` (usa `geografia`); `historico` (usa `linha`); e
`documentacao` (usa `geografia` e `linha`). Cada pacote é uma visão e tem seu
diagrama, gerado do próprio modelo. `diagramas/modelo-completo.svg` reúne
todas.

![Pacotes da ontologia](diagramas/pacotes.svg)

### 9.1 Visão 1 — Geografia (`geografia`)

![Visão 1 — geografia](diagramas/visao1-geografia.svg)

| Classe | Estereótipo | Descrição |
|---|---|---|
| `AreaDeEscalada` | `collective` | Lugar reconhecido pela comunidade como destino de bouldering; seus membros são os blocos. Atributo `nome`. Ex.: Morro do Moreno. |
| `Complexo` | `collective` | Agrupamento de blocos próximos tratado como unidade de orientação e acesso. Atributo `nome`. Ex.: Complexo da Jaqueira. |
| `Bloco` | `kind` | Bloco de rocha individual. Atributo `nome`. Ex.: Bloco da Jaqueira. |
| `Agarra` | `kind` | Parte do bloco usada como apoio, inclusive a borda da virada. Atributo `nome [0..1]`. |
| `ZonaDeQueda` | `kind` | Área do terreno ao pé do bloco onde cai quem cai de um boulder. Atributo `base: CondicaoDaBase`. |
| `CondicaoDaBase` | `enum` | `plana`, `inclinada`, `irregular`. |

| Associação | Estereótipo | Multiplicidade | Descrição |
|---|---|---|---|
| `AreaDeEscalada.blocos` | `@membership` | todo `[1]` — membros `[1..*]` | Os blocos são membros da área; cada bloco está em exatamente uma área. |
| `Complexo.blocos` | `@membership` | todo `[0..1]` — membros `[2..*]` | Os blocos são membros do complexo; um bloco está em no máximo um complexo. |
| `ficaEm` | — | `Complexo [0..*]` — `[1] const AreaDeEscalada` | O complexo fica em uma única área. |
| `Bloco.agarras` | `@componenthood` | todo `[1] const` — partes `[1..*]` | As agarras são componentes do bloco; cada agarra é de um único bloco, do qual não muda. |

### 9.2 Visão 2 — A linha (`linha`)

![Visão 2 — linha](diagramas/visao2-linha.svg)

| Classe | Estereótipo | Descrição |
|---|---|---|
| `Boulder` | `kind` | Linha estabelecida pela comunidade sobre um bloco. Atributos `nome [0..1]` (projetos podem não ter nome) e `descricao` (como fazê-lo). Ex.: Jaca com Mel. |
| `Projeto` | `phase` | Boulder ainda não encadenado. |
| `BoulderConsolidado` | `phase` | Boulder que já teve a primeira ascensão. |
| `Problema` | `subkind` | Boulder definido também por uma regra de execução (critério em D2). Atributo `regra` (`const`). |
| `Travessia` | `subkind` | Boulder que percorre o bloco predominantemente na horizontal. Atributo `sentido` (`const`). |
| `Highball` | `subkind` | Boulder alto, em que uma queda das partes finais tem consequência grave mesmo com crashpads. |
| `Grau` | `quality` | Grau de consenso de um boulder consolidado. Atributo `valor: GrauV`, mutável. |
| `ProjetoFechado` | `role` | Projeto que alguém reservou para si (D17). |
| `GrauV` | `datatype` | Inteiro não negativo (`numero`), escrito com o prefixo V; escala aberta. |
| `SentidoDaTravessia` | `enum` | `esquerdaParaDireita`, `direitaParaEsquerda`. |

| Associação | Estereótipo | Multiplicidade | Descrição |
|---|---|---|---|
| `estaEm` | — | `Boulder [0..*]` — `[1] const Bloco` | O boulder está sobre um único bloco, do qual não muda. |
| `comecaEm` | — | `[0..*]` — `[1..*] const Agarra` | As agarras da saída. |
| `terminaEm` | — | `[0..*]` — `[1..*] const Agarra` | As agarras ou a borda da virada. |
| `caiEm` | — | `[1..*]` — `[1] ZonaDeQueda` | A zona onde cai quem cai do boulder. |
| `derivaDe` | — | `[0..*]` — `[0..*] const Boulder` | O boulder é definido a partir de outro. |
| `Grau` → `BoulderConsolidado` | `@characterization` | `[1]` — `[1] const` | O grau caracteriza um único boulder consolidado, que tem um único grau. |
| `cicloDeVida` | genset | disjoint complete | Todo boulder é projeto ou consolidado, nunca ambos. |

### 9.3 Visão 3 — História (`historico`)

![Visão 3 — histórico](diagramas/visao3-historico.svg)

| Classe | Estereótipo | Descrição |
|---|---|---|
| `Pessoa` | `kind` | Uma pessoa. Atributos `nome` e `apelidos [*]`. |
| `Abertura` | `event` | Alguém identificou a linha, limpou a rocha e a propôs; o boulder passa a existir, como projeto. Atributo `ano`. |
| `Ascensao` | `event` | Escalada bem-sucedida de um boulder do início ao fim, sem cair, por uma pessoa. Atributo `ano`. |
| `PrimeiraAscensao` | `subkind` | A FA de um boulder. Atributo `grauProposto`. |
| `Repeticao` | `subkind` | Ascensão posterior à FA. Atributo `grauSugerido [0..1]`. |
| `Escalador` | `historicalRole` | Pessoa que já escalou algum boulder; derivado de `Pessoa.realizou`. |
| `Conquistador` | `historicalRole` | Pessoa que fez a FA de algum boulder; derivado da participação em `PrimeiraAscensao`. |
| `Repetidor` | `historicalRole` | Pessoa que repetiu algum boulder; derivado da participação em `Repeticao`. |
| `Abridor` | `historicalRole` | Pessoa que abriu algum boulder; derivado da participação em `Abertura`. |
| `RevisaoDeGrau` | `event` | Mudança do grau de consenso aceita pela comunidade: subir ou decotar. Atributos `ano`, `grauAnterior`, `grauNovo`. |
| `DonoDoProjeto` | `role` | Pessoa que reservou um projeto para si (D17). |
| `ReservaDeProjeto` | `relator` | O direito, reconhecido pela comunidade, de o dono ser o único a tentar o projeto. |

| Associação | Estereótipo | Multiplicidade | Descrição |
|---|---|---|---|
| `abriu` | `@participation` | `Pessoa [1..*] const` — `[0..*] addOnly Abertura` | Uma ou mais pessoas abriram o boulder. |
| `foiCriadoEm` | `@creation` | `Boulder [1] const` — `[1] const Abertura` | A abertura fez o boulder existir; cada abertura é a de um boulder. |
| `realizou` | `@participation` | `Pessoa [1] const` — `[0..*] addOnly Ascensao` | A pessoa escalou o boulder nesta ascensão. |
| `foiEscaladoEm` | `@participation` | `Boulder [1] const` — `[0..*] addOnly Ascensao` | O boulder foi escalado nesta ascensão. |
| `foiConsolidadoPor` | `@change` | `Boulder [1] const` — `[0..1] addOnly PrimeiraAscensao` | A FA levou o boulder de projeto a consolidado. Especializa `foiEscaladoEm`. |
| `ordemDaAscensao` | genset | disjoint complete | Toda ascensão é a primeira ou uma repetição. |
| `nasceuEm` | `@creation` | `Grau [1] const` — `[1] const PrimeiraAscensao` | A FA fez existir o grau, com o valor proposto. |
| `foiRevistoEm` | `@change` | `Grau [1] const` — `[0..*] addOnly RevisaoDeGrau` | O grau mudou de valor nesta revisão. |
| `propos` | `@participation` | `Pessoa [1..*] const` — `[0..*] addOnly RevisaoDeGrau` | Uma ou mais pessoas propuseram a revisão. |
| `ReservaDeProjeto` → `DonoDoProjeto` | `@mediation` | `[1..*]` — `[1] const` | Uma pessoa pode ter vários projetos fechados. |
| `ReservaDeProjeto` → `ProjetoFechado` | `@mediation` | `[1]` — `[1] const` | Um projeto fechado tem uma reserva. |

Na exportação gUFO, os papéis históricos são escritos como definições, por
exemplo `Conquistador ≡ Pessoa ⊓ ∃realizou.PrimeiraAscensao`, o que garante que
nunca deixem de valer.

### 9.4 Visão 4 — Documentação (`documentacao`)

![Visão 4 — documentação](diagramas/visao4-documentacao.svg)

| Classe | Estereótipo | Descrição |
|---|---|---|
| `Croqui` | `kind` | Guia de escalada de uma área, publicado em edições (objeto de informação, UFO-C). Atributos `titulo`, `edicao`, `ano`. |
| `FichaDoBoulder` | `kind` | Trecho de uma edição dedicado a um boulder: nome, grau, descrição, crédito de FA. Atributo `grau [0..1]`: consenso, se o boulder é consolidado; estimativa ou nenhum, se é projeto. |
| `FotoDoCroqui` | `kind` | Fotografia de um bloco publicada no croqui, com os boulders desenhados por cima. |
| `Marcacao` | `kind` | Traçado sobre uma foto que indica o percurso de um boulder, do início ao fim. Atributo `numero`. |

| Associação | Estereótipo | Multiplicidade | Descrição |
|---|---|---|---|
| `Croqui.fichas` | `@componenthood` | `[1]` — `[1..*]` | As fichas são componentes do croqui. |
| `Croqui.fotos` | `@componenthood` | `[1]` — `[1..*]` | As fotos são componentes do croqui. |
| `FotoDoCroqui.marcacoes` | `@componenthood` | `[1]` — `[1..*]` | As marcações são componentes da foto. |
| `descreve` | — | `FichaDoBoulder [0..*]` — `[1] const Boulder` | A ficha descreve um boulder. |
| `cobre` | — | `Croqui [0..*]` — `[1] const AreaDeEscalada` | O croqui descreve uma área. |
| `mostra` | — | `FotoDoCroqui [0..*]` — `[1..*] const Bloco` | A foto mostra um ou mais blocos; uma foto publicada não muda o que mostra. |
| `representa` | — | `Marcacao [0..*]` — `[1] const Boulder` | A marcação representa um boulder. |

## 10. Restrições de integridade

Restrições que a sintaxe de Tonto não expressa e que fazem parte da
conceitualização (candidatas a OCL ou SHACL):

- **R1.** Todo bloco membro de um complexo é membro da área em que o complexo
  fica.
- **R2.** As agarras de `comecaEm` e `terminaEm` de um boulder são partes do
  bloco em que ele está.
- **R3.** Um `Projeto` não foi escalado em nenhuma `Ascensao`. Um
  `BoulderConsolidado` está ligado a exatamente uma `PrimeiraAscensao` por
  `foiConsolidadoPor`.
- **R4.** Um boulder tem no máximo uma `PrimeiraAscensao`. Toda `Repeticao`
  dele tem ano maior ou igual ao da FA, e a FA tem ano maior ou igual ao da
  abertura.
- **R5.** Uma edição de croqui tem no máximo uma ficha por boulder.
- **R6.** `derivaDe` é irreflexiva e acíclica.
- **R7.** Os boulders ligados por `derivaDe` estão no mesmo bloco.
- **R8.** Uma marcação de uma foto representa um boulder que está num bloco
  mostrado pela foto.
- **R9.** O bloco de um boulder descrito por um croqui é membro da área que o
  croqui cobre.
- **R10.** `GrauV.numero` é um inteiro maior ou igual a zero.
- **R11.** O valor inicial do `Grau` é o `grauProposto` da FA em que nasceu.
  Em cada `RevisaoDeGrau`, `grauAnterior` é o valor do grau antes dela e
  `grauNovo`, depois; os dois diferem, e o ano da revisão é maior ou igual ao
  da FA.

Violações dessas restrições num croqui são as contradições que um editor quer
encontrar: duas fichas, com dois graus, para o mesmo boulder na mesma edição
(R5); uma FA anterior à abertura (R4); uma linha que "entra" num boulder de
outro bloco (R7).

## 11. Validação

`tonto check --anti-patterns` sobre os cinco arquivos: **0 erros, 0 avisos.**
Restam:

- **Três dicas `whole-with-one-part`** (a área, a foto e o bloco podem ter um
  único membro ou componente modelado). São intencionais: há áreas com um só
  bloco e fotos com uma só linha; as demais partes da foto (a imagem) e do
  bloco (a rocha, as faces) estão fora do escopo (D18).
- **Informações de ciclos de associação (`AssocCyc`) e de abstração imprecisa
  (`ImpAbs`).** Os ciclos são tratados por R1, R2, R7, R8 e R9, exceto os
  que passam por `propos` e `nasceuEm`, que não pedem restrição: quem propõe
  uma revisão pode ou não ser o conquistador, ou quem abriu o boulder. `estaEm`,
  `comecaEm` etc. valem de fato para todos os subtipos de boulder.
- **`BinOver` em `derivaDe`**, tratada por R6.

Na exportação gUFO (`bouldering.ttl`), três construções não têm correspondente
direto, e a ferramenta as registra:

- Os papéis históricos viram definições.
- A disjunção entre `Projeto` e `BoulderConsolidado` é omitida, pois as duas
  fases valem para o mesmo boulder em momentos diferentes.
- `@change` não tem superpropriedade em gUFO.

## 12. Exemplos de instanciação

Os grafos instanciam o modelo com dados reais do Croqui do Morro do Moreno (1ª
edição). Cada nó é um indivíduo (`nome : Classe`); cada aresta é uma instância
de associação. Agarras não têm nome no croqui; são identificadas por letras.

Onde o croqui não traz um dado que o modelo exige, isso é dito no próprio nó,
em vez de inventar um valor. A ontologia diz o que **existe** (toda FA teve um
conquistador e um ano); o croqui nem sempre diz **quem** ou **quando**.

### 12.1 Grafo 1 — Mereologia e ciclo de vida (CQ01, CQ05; D4)

```mermaid
flowchart TB
    moreno["Morro do Moreno : AreaDeEscalada"]
    cJaq["Complexo da Jaqueira : Complexo"]
    cDes["Complexo do Desconhecido : Complexo"]
    bJaq["Bloco da Jaqueira : Bloco"]
    bZum["Bloco do Zumbi : Bloco"]
    bMus["Bloco do Musgo Verde : Bloco"]
    bDes["Bloco do Desconhecido : Bloco"]
    bFlu["Bloco do Flutuante : Bloco"]
    bDow["Bloco do Downhill : Bloco"]
    p1["(sem nome) : Projeto<br/>nº 1 no croqui"]
    p2["(sem nome) : Projeto<br/>nº 2 no croqui"]
    disco["Disco : BoulderConsolidado"]

    cJaq -- ficaEm --> moreno
    cDes -- ficaEm --> moreno
    cJaq -- blocos --> bJaq & bZum & bMus
    cDes -- blocos --> bDes & bFlu
    moreno -- blocos --> bJaq & bZum & bMus & bDes & bFlu & bDow
    p1 -- estaEm --> bDow
    p2 -- estaEm --> bDow
    disco -- estaEm --> bFlu
```

- **CQ01:** o Complexo da Jaqueira tem o Bloco da Jaqueira, o Bloco do Zumbi e
  o Bloco do Musgo Verde, e fica no Morro do Moreno.
- **D4:** o Bloco do Downhill não pertence a nenhum complexo, mas é membro da
  área.
- **CQ05:** os boulders do Bloco do Downhill são todos projetos (o croqui
  lista oito, sem nome; dois aparecem no grafo). No Bloco do Flutuante, Disco
  está consolidado.

### 12.2 Grafo 2 — A família de linhas do Bloco do Zumbi (CQ02, CQ12, CQ14, CQ15; D2, D5, D7)

Todos os boulders abaixo estão no Bloco do Zumbi (`estaEm`, omitido para
legibilidade) e tiveram a FA feita por Caio Afeto em 2017.

```mermaid
flowchart TB
    agA["agA : Agarra<br/>(saída do Bote na Quina)"]
    agB["agB : Agarra<br/>(agarra invertida da saída do Pescotapa)"]
    agC["agC : Agarra<br/>(virada do Vivo)"]
    agD["agD : Agarra<br/>(virada do Morto)"]
    bote["Bote na Quina : Problema, BoulderConsolidado<br/>regra = dar um bote do agarrão até a borda"]
    morto["Morto : BoulderConsolidado"]
    vivo["Vivo : BoulderConsolidado"]
    cadaver["Cadáver : BoulderConsolidado"]
    pesco["Pescotapa : BoulderConsolidado"]
    puxao["Puxão de Orelha : BoulderConsolidado"]

    bote & morto & vivo & cadaver -- comecaEm --> agA
    pesco & puxao -- comecaEm --> agB
    vivo & pesco -- terminaEm --> agC
    morto & cadaver -- terminaEm --> agD
    morto -- derivaDe --> bote
    vivo -- derivaDe --> bote
    cadaver -- derivaDe --> bote
    cadaver -- derivaDe --> morto
    pesco -- derivaDe --> vivo
    puxao -- derivaDe --> pesco
```

- **CQ12:** Bote na Quina, Morto, Vivo e Cadáver compartilham a saída agA;
  Pescotapa e Puxão de Orelha, a saída agB; Vivo e Pescotapa, a virada agC;
  Morto e Cadáver, a virada agD.
- **CQ14:** no Bloco do Zumbi, Bote na Quina é um problema: sua regra (um bote
  obrigatório até a borda) não decorre das agarras de saída e de virada.
- **Critério D2 aplicado:** o croqui também chama o Puxão de Orelha de
  "problema", mas o que o distingue do Pescotapa é a virada, mais à esquerda.
  As agarras bastam para defini-lo; pelo critério, é um boulder. Este é um
  exemplo de a ontologia não reproduzir o croqui um para um.
- **CQ15:** derivam do Bote na Quina: Morto, Vivo e Cadáver.

### 12.3 Grafo 3 — Abertura, FA e grau: o Hereditário (CQ04, CQ06, CQ07; D9, D10, D11, D16)

```mermaid
flowchart TB
    caio["Caio Salomão Amador : Pessoa, Abridor, Conquistador<br/>apelidos = [Caio Afeto]"]
    alex["Alex Mendes : Pessoa, Conquistador<br/>apelidos = [Alekinho]"]
    ab["ab1 : Abertura<br/>ano = 2008 *"]
    fa1["fa1 : PrimeiraAscensao<br/>ano = 2010<br/>grauProposto: não registrado no croqui"]
    fa2["fa2 : PrimeiraAscensao<br/>ano = 2023"]
    fa3["fa3 : PrimeiraAscensao<br/>conquistador e ano: não registrados (FA?, ANO?)"]
    her["Hereditário : BoulderConsolidado"]
    heranca["Herança : BoulderConsolidado"]
    impacto["Impacto Ambiental : BoulderConsolidado"]
    bHer["Bloco do Hereditário : Bloco"]
    cCar["Complexo do Caramujo : Complexo"]
    croqui["Croqui do Morro do Moreno : Croqui<br/>edicao = 1, ano = 2025"]
    f1["f1 : FichaDoBoulder<br/>grau = V8"]
    g1["g1 : Grau<br/>valor = V8"]
    f2["f2 : FichaDoBoulder<br/>grau = V10"]
    f3["f3 : FichaDoBoulder<br/>grau = V4"]

    caio -- abriu --> ab
    her -- foiCriadoEm --> ab
    caio -- realizou --> fa1
    her -- foiConsolidadoPor --> fa1
    alex -- realizou --> fa2
    heranca -- foiConsolidadoPor --> fa2
    impacto -- foiConsolidadoPor --> fa3
    heranca -- derivaDe --> her
    her & heranca & impacto -- estaEm --> bHer
    cCar -- blocos --> bHer
    croqui -- fichas --> f1 & f2 & f3
    f1 -- descreve --> her
    g1 -- caracteriza --> her
    g1 -- nasceuEm --> fa1
    f2 -- descreve --> heranca
    f3 -- descreve --> impacto
```

\* Primeiro registro: em 2008 o Hereditário já era citado como "projeto antigo
e teimoso, possível V8".

- **CQ06:** a FA do Hereditário foi feita por Caio Afeto, em 2010.
- **D9:** a abertura (2008 ou antes) e a FA (2010) são eventos distintos.
- **D16:** os apelidos ligam "Caio Afeto" a Caio Salomão Amador.
- **CQ07:** Caio Afeto conquistou o Hereditário, no Complexo do Caramujo.
- **CQ04:** o grau de consenso é V8 (`g1`, como afirma a ficha da 1ª edição); o grau proposto na
  FA não está no croqui. A QC é respondível pelo modelo, mas depende de uma
  fonte que o registre (especialistas, plataformas).
- **Impacto Ambiental:** o croqui não sabe quem fez a FA nem quando. O modelo
  diz que ela aconteceu, porque o boulder está consolidado, e deixa o
  conquistador e o ano como dados a obter.

### 12.4 Grafo 4 — Uma foto do croqui: o Bloco da Jaqueira (CQ03, CQ11, CQ13; D14, D15)

```mermaid
flowchart TB
    croqui["Croqui do Morro do Moreno : Croqui<br/>edicao = 1"]
    foto["fotoJaqueira : FotoDoCroqui"]
    bJaq["Bloco da Jaqueira : Bloco"]
    m1["m1 : Marcacao<br/>numero = 1"]
    m2["m2 : Marcacao<br/>numero = 2"]
    m3["m3 : Marcacao<br/>numero = 3"]
    m4["m4 : Marcacao<br/>numero = 4"]
    m5["m5 : Marcacao<br/>numero = 5"]
    jaca["Jaca com Mel : BoulderConsolidado<br/>ficha: V0"]
    pastel["Pastel de Jaca : BoulderConsolidado<br/>ficha: V3"]
    pe["Pé na Jaca : BoulderConsolidado<br/>ficha: V3"]
    doce["Doce de Jaca : Travessia, BoulderConsolidado<br/>sentido = esquerdaParaDireita<br/>ficha: V3"]
    carne["Carne de Jaca : BoulderConsolidado<br/>ficha: V0"]
    gabriel["Gabriel Rezende : Pessoa, Conquistador<br/>apelidos = [Treme Treme]"]
    faDoce["faDoce : PrimeiraAscensao<br/>ano = 2023"]

    croqui -- fotos --> foto
    foto -- mostra --> bJaq
    foto -- marcacoes --> m1 & m2 & m3 & m4 & m5
    m1 -- representa --> jaca
    m2 -- representa --> pastel
    m3 -- representa --> pe
    m4 -- representa --> doce
    m5 -- representa --> carne
    gabriel -- realizou --> faDoce
    doce -- foiConsolidadoPor --> faDoce
```

O grau aparece abreviado nos nós ("ficha: V3"); cada um é uma
`FichaDoBoulder` da 1ª edição que `descreve` o boulder e, por ser o consenso
da época, também o valor do `Grau` que caracteriza o boulder, como no Grafo 3.

- **CQ13:** a foto do Bloco da Jaqueira representa Jaca com Mel (1), Pastel de
  Jaca (2), Pé na Jaca (3), Doce de Jaca (4) e Carne de Jaca (5).
- **CQ11:** no Bloco da Jaqueira, a única travessia é Doce de Jaca, da
  esquerda para a direita.
- **CQ03** (restrita a este bloco): entre V3 e V5 estão Pastel de Jaca, Pé na
  Jaca e Doce de Jaca.
- **D16:** o croqui credita a FA do Doce de Jaca a "Treme Treme", e a do
  Arapuca a "Gabriel Rezende - 'Treme Treme'"; os apelidos fazem das duas a
  mesma pessoa.

### 12.5 QCs sem dados no croqui

- **CQ08 e CQ09:** o croqui não registra repetições nem graus sugeridos.
- **CQ16:** o croqui, na 1ª edição, não registra revisões de grau; elas
  aparecerão como diferenças entre fichas de edições sucessivas.
- **CQ17:** o croqui não diz quais projetos estão fechados nem quem é o dono.
- **CQ10:** o ícone de highball/base irregular é gráfico e não distingue as
  duas coisas.

O modelo responde a essas QCs, mas os dados teriam de vir de especialistas
ou de plataformas de registro.

## 13. Considerações finais

A ontologia separa o que o croqui apresenta junto:

- a rocha, a linha sobre ela, o modo prescrito de fazê-la e a representação
  gráfica da linha;
- o grau de consenso, qualidade do boulder que nasce na FA e muda em
  revisões, dos graus que a comunidade propõe, sugere e publica;
- a história da linha (abertura, primeira ascensão, repetições), da qual
  derivam os papéis das pessoas.

As decisões de escopo (sem tipologia de agarras, sem cor de marcação,
descrição como texto) mantêm estruturado apenas o que as questões de
competência consultam.

Trabalhos futuros:

- Expressar as restrições da Seção 10 em SHACL. `tonto gufo --snapshot` já
  gera formas para limites e disjunções.
- Estruturar a regra dos problemas (agarras proibidas, movimentos
  obrigatórios).
- Especializar `derivaDe` (variante, link-up, sucessora de linha alterada por
  agarra quebrada).
- Incluir estilo de ascensão e outras escalas de graduação.
- Popular um grafo de conhecimento com o croqui completo e responder às QCs em
  SPARQL.

## Referências

- ALMEIDA, J. P. A.; GUIZZARDI, G.; SALES, T. P.; FALBO, R. A. gUFO: a
  lightweight implementation of the Unified Foundational Ontology (UFO). 2019.
- GUIZZARDI, G. *Ontological Foundations for Structural Conceptual Models*.
  Enschede: Telematica Instituut, 2005.
- GUIZZARDI, G.; FALBO, R. A.; GUIZZARDI, R. S. S. Grounding software domain
  ontologies in the Unified Foundational Ontology (UFO): the case of the ODE
  software process ontology. In: CIbSE, 2008.
- GUIZZARDI, G.; WAGNER, G.; FALBO, R. A.; GUIZZARDI, R. S. S.; ALMEIDA, J. P. A.
  Towards ontological foundations for the conceptual modeling of events. In:
  ER 2013. LNCS 8217, p. 327–341.
- GUIZZARDI, G. et al. Endurant types in ontology-driven conceptual modeling:
  towards OntoUML 2.0. In: ER 2018. LNCS 11157, p. 136–150.
- TOCA ESCALADA. *Croqui do Morro do Moreno*, 1ª edição. Vila Velha, ES, 2025.
- Documentação da linguagem Tonto (`tonto guide`, `tonto patterns`).
