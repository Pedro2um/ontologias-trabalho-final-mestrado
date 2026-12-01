# A ontologia de bouldering, passo a passo

Este documento explica a ontologia na ordem em que ela pode ser construída
(e apresentada): do que existe no mundo físico até o que a comunidade cria
sobre ele. Para cada passo, diz o que foi modelado, com que estereótipo e por
quê, e qual alternativa foi descartada. O relatório (`relatorio.md`) traz as
tabelas de classes e associações; este texto traz o raciocínio.

**Sobre os nomes.** Cada classe se chama pelo termo que a comunidade
brasileira de escalada usa, português ou emprestado do inglês (`Boulder`,
`Highball`). Os sinônimos ("pico", "setor", "proj", "FA", "mandar") estão na
documentação de cada classe, e cada uma tem rótulo em português e em inglês.
O glossário completo está na Seção 5 do relatório.

---

## Passo 0 — O vocabulário da UFO em cinco minutos

A OntoUML (e Tonto) classifica cada tipo por duas perguntas.

**1. Que natureza têm as instâncias?**

| Natureza | O que é | Estereótipo que a introduz |
|---|---|---|
| Objeto funcional | Uma coisa com partes de papéis distintos | `kind` |
| Coletivo | Um grupo de membros uniformes | `collective` |
| Relator | Uma relação "coisificada", que depende de duas ou mais coisas | `relator` |
| Evento | Algo que aconteceu e acabou | `event` |

**2. A instância pode deixar de ser do tipo sem deixar de existir?**

| Rigidez | Significado | Estereótipos |
|---|---|---|
| Rígido | Nunca deixa de ser: um bloco é sempre um bloco. | `kind`, `subkind` |
| Anti-rígido, por condição intrínseca | Muda de fase: um boulder passa de projeto a consolidado. | `phase` |
| Anti-rígido, por relação | Vale enquanto uma relação existe. | `role` |
| Anti-rígido, por história | Vale porque algo aconteceu, e nunca deixa de valer: quem fez uma FA sempre a terá feito. | `historicalRole` |

Toda decisão abaixo é uma resposta a essas duas perguntas.

---

## Passo 1 — A rocha: `Bloco` e `Agarra`

**O que é.** O bloco é um pedaço de rocha: existe sem a comunidade de
escalada, pode ser fotografado, tem partes.

**Estereótipo.** `kind Bloco`, porque é um objeto físico que fornece a própria
identidade (um bloco é este bloco, e não outro) e nunca deixa de ser bloco.

**Partes.** As agarras são partes do bloco (`@componenthood`): saliências,
reentrâncias e a borda do topo. Cada uma tem papel distinto, por isso é
componente e não membro. Um bloco tem pelo menos duas agarras (todo e parte
precisam ser coisas diferentes: princípio da suplementação fraca).

**Por que a agarra é uma entidade.** O croqui descreve boulders uns em
relação aos outros: "mesma saída do Bote na Quina", "vira no Jaca com Mel". Se
a saída fosse um texto, "a mesma saída" seria impossível de consultar. Com a
agarra como entidade, dois boulders que começam no mesmo lugar apontam para o
mesmo indivíduo.

**Por que a agarra não tem tipo.** Os nomes de agarra (reglete, batente,
invertida, abaulado) misturam a forma com a maneira de usar e variam entre
regiões. O modelo diz *onde* a linha começa e termina; *como* fica na
descrição do boulder (Passo 4). Uma agarra pode ter nome próprio ("o Jorge"),
por isso `nome [0..1]`.

---

## Passo 2 — Agrupando rochas: `AreaDeEscalada` e `Complexo`

**O que são.** A área (Morro do Moreno) e o complexo (Complexo da Jaqueira)
são agrupamentos de blocos feitos pela comunidade para orientação e acesso.

**Estereótipo.** `collective`. Os blocos de um complexo são membros
uniformes: nenhum desempenha papel distinto no todo, como faria o motor de um
carro. Por isso a relação é `@membership`, e não `@componenthood`.

**Multiplicidades e por quê:**

- Todo bloco é membro de exatamente uma área (`[1]`).
- Um bloco é membro de no máximo um complexo (`[0..1]`): há blocos isolados,
  fora de qualquer complexo (no Morro do Moreno, o Bloco do Downhill), e eles
  continuam na área.
- Um complexo tem pelo menos dois blocos (`[2..*]`): agrupar um só bloco não é
  agrupar.
- O complexo fica numa área (`ficaEm`).

**Alternativa descartada.** A cadeia área ⊃ complexo ⊃ bloco deixaria blocos
isolados fora da área. Conceitualmente o complexo é uma *subcoleção* da área,
mas Tonto só admite uma subcoleção de cada tipo por coletivo; por isso a
ligação é uma associação comum (`ficaEm`), com a restrição de que todo bloco de
um complexo está na área do complexo.

---

## Passo 3 — O terreno: `ZonaDeQueda`

**O que é.** O chão onde cai quem cai de um boulder.

**Estereótipo.** `kind`. Tem a condição da base (`plana`, `inclinada`,
`irregular`), que pode mudar com o tempo (erosão, pedras), por isso não é
constante.

**Por que a zona é do boulder, e não do bloco.** Dois boulders do mesmo bloco
podem cair em lados diferentes, um em chão plano e outro sobre pedras. E dois
boulders vizinhos podem cair no mesmo lugar, por isso `caiEm` admite vários
boulders por zona.

---

## Passo 4 — A linha: `Boulder`

Este é o passo central da ontologia.

**O que é.** Um boulder ("Jaca com Mel - V0") não é a rocha. É uma linha que
a comunidade estabeleceu sobre a rocha: começa em certas agarras, termina em
outras e tem um nome, um grau e uma história. Um bloco tem vários boulders (o
Bloco do Zumbi tem nove). Se a comunidade deixasse de existir, a rocha
continuaria lá; o boulder, não.

**Estereótipo.** `kind`. O boulder fornece a própria identidade: Jaca com Mel
e Pastel de Jaca são dois boulders no mesmo bloco. Na UFO-C ele é um *objeto
social*; a OntoUML não tem estereótipo próprio para isso, e `kind` é o uso
consolidado.

**Ligações:**

| Associação | Significado | Por que assim |
|---|---|---|
| `estaEm` → `Bloco` `[1] const` | O boulder está sobre um bloco e nunca muda de bloco. | Mudar de bloco seria outra linha. |
| `comecaEm` → `Agarra` `[1..*] const` | A saída. | Mudar a saída é outra linha (é assim que nascem as variantes). |
| `terminaEm` → `Agarra` `[1..*] const` | A virada. | Idem. |
| `caiEm` → `ZonaDeQueda` | Onde se cai. | Passo 3. |
| `derivaDe` → `Boulder` | O boulder é definido a partir de outro. | Passo 6. |

**Atributos:**

- `nome [0..1]`: projetos muitas vezes não têm nome.
- `descricao`: a instrução de como fazer o boulder, em texto livre ("saída em
  invertida e vira no Jaca com Mel"). Estruturar o movimento exigiria uma
  ontologia de movimento, fora do escopo. O que é estruturado é só o que as
  questões de competência consultam.

**Por que essas associações não têm estereótipo.** Não são *materiais*:
nenhum relator as funda. Também não são *parthood*: a linha não é parte da
rocha. A OntoUML não tem estereótipo para a dependência de um objeto social
em relação a objetos físicos, e uma associação sem estereótipo é a escolha
honesta.

---

## Passo 5 — Tipos de boulder: `Problema`, `Travessia`, `Highball`

Os três são `subkind` de `Boulder`: subtipos **rígidos**. Um boulder que é
travessia é travessia desde sempre e para sempre; a geometria da linha não
muda.

**`Problema`.** Um boulder com um jeito específico e obrigatório de fazer:
"tem que pular da agarra x para a y", "sem usar o batente". Todo problema é um
boulder, mas nem todo boulder é um problema.

- **Critério:** a regra é uma condição de execução que **não decorre das
  agarras de saída e de virada**, ou seja, uma obrigação (um bote, um salto) ou
  uma restrição (uma agarra proibida). Se as agarras de saída e de virada
  bastam para definir a linha, ela é só um boulder.
- **Exemplo:** no Bloco do Zumbi, o Bote na Quina é problema, porque o bote até
  a borda é obrigatório. O Puxão de Orelha o croqui também chama de
  "problema", mas o que o distingue do Pescotapa é a virada, mais à esquerda;
  pelo critério, é um boulder.

- A `regra` é constante (`const`) porque faz parte da identidade da linha: o
  mesmo percurso sem a regra é outro boulder.
- Por isso é `subkind` (rígido), e não `phase` (um boulder não "vira"
  problema) nem `role` (não depende de relação nenhuma).

**`Travessia`.** Um boulder que percorre o bloco na horizontal, com `sentido`
(da esquerda para a direita ou o contrário). Não há o subtipo complementar
"linha direta", porque boa parte dos boulders não é nem uma coisa nem outra
(diagonais, tetos), e o modelo não força uma classificação que a comunidade
não faz.

**`Highball`.** Um boulder alto, em que uma queda das partes finais tem
consequência grave mesmo com crashpads. O termo é usado em inglês pela
comunidade. O croqui usa um único ícone para "highball/base irregular", mas o
modelo separa os dois: altura é do boulder, base é da zona de queda (Passo 3).

Os três subtipos se sobrepõem: um problema pode ser travessia e highball ao
mesmo tempo.

---

## Passo 6 — Boulders definidos por outros: `derivaDe`

Na prática, a comunidade descreve um bloco como uma família de linhas:

- "mesma saída do Bote na Quina, mas segue para a esquerda";
- "entra no Karatê";
- "Adamantium SDS": o Adamantium com saída sentada.

`derivaDe` registra isso. Junto com as agarras compartilhadas (Passo 1),
permite consultar a família de um boulder. Restrições: não há derivação de si
mesmo nem em ciclo, e só entre boulders do mesmo bloco.

---

## Passo 7 — O ciclo de vida: `Projeto` e `BoulderConsolidado`

**O que é.** Antes de alguém encadenar uma linha, ela é um *projeto*; depois,
um boulder *consolidado*. É a mesma linha nos dois momentos: o Hereditário era
"projeto, possível V8" em 2008 e é o Hereditário V8 hoje.

**Estereótipo.** `phase`, numa partição disjunta e completa: todo boulder
está em exatamente uma das duas fases. É anti-rígido, porque o boulder muda de
fase sem deixar de ser o mesmo boulder.

**O que muda a fase.** A primeira ascensão (Passo 9), pela relação
`@change foiConsolidadoPor`.

**Alternativa descartada.** Projeto e boulder como classes diferentes. Isso
diria que a FA destrói o projeto e cria outra coisa, e o nome, a descrição e o
grau estimado se perderiam.

---

## Passo 8 — Pessoas: `Pessoa`

`kind Pessoa`, com `nome` e `apelidos [*]`. Os apelidos estão no modelo porque
a comunidade credita pessoas ora pelo nome, ora pelo apelido: "Treme Treme" é
Gabriel Rezende, "Caio Afeto" é Caio Salomão Amador. Sem isso, uma pessoa vira
duas.

---

## Passo 9 — O que aconteceu: `Abertura`, `Ascensao`, `PrimeiraAscensao`, `Repeticao`

**Por que eventos.** Uma ascensão aconteceu, num ano, e acabou. Ela não é uma
propriedade do boulder nem da pessoa: é algo de que os dois participaram. A
UFO-B modela isso como `event`, com relações de participação.

**`Abertura`** (`event`). Alguém identificou a linha, limpou a rocha e a
propôs. É o evento que **cria** o boulder (`@creation foiCriadoEm`), ainda
como projeto. Pessoas participam dele (`abriu`).

**`Ascensao`** (`event`). Uma escalada bem-sucedida do início ao fim, sem
cair, por uma pessoa (`realizou`, `[1]`) de um boulder (`foiEscaladoEm`). Se
divide, de modo disjunto e completo, em:

- **`PrimeiraAscensao`** (FA, `subkind`): a primeira. Tem `grauProposto`, o
  grau que o conquistador propõe. É também o evento que **muda** o boulder de
  projeto para consolidado (`@change foiConsolidadoPor`, que especializa
  `foiEscaladoEm`).
- **`Repeticao`** (`subkind`): as seguintes. Tem `grauSugerido [0..1]`, porque
  o repetidor pode não sugerir grau.

**Por que abertura e FA são separadas.** Quem abre nem sempre é quem encadena,
e nem no mesmo ano: o Hereditário foi projeto de Caio Afeto desde 2008 e teve
a FA em 2010.

**Por que os anos são `const`.** Um evento acabou; nada nele muda.

**Por que as relações saem de `Pessoa`, e não de `Conquistador`.** Quem fez
uma FA continua sendo quem a fez mesmo que pare de escalar. A participação é
um fato sobre a pessoa; o papel é derivado dela (Passo 10).

---

## Passo 10 — Os papéis das pessoas: `Escalador`, `Conquistador`, `Repetidor`, `Abridor`

**Estereótipo.** `historicalRole`, derivado do evento:

| Papel | Derivado de |
|---|---|
| `Escalador` | `Pessoa.realizou` (alguma ascensão) |
| `Conquistador` | Participação em uma `PrimeiraAscensao` |
| `Repetidor` | Participação em uma `Repeticao` |
| `Abridor` | Participação em uma `Abertura` |

**Por que não `role`.** Um `role` vale enquanto uma relação existe (um
empregado é empregado enquanto o emprego existe). Ter feito uma FA nunca deixa
de ter acontecido. Um papel histórico é anti-rígido (nem toda pessoa é
conquistadora) mas, uma vez adquirido, não se perde. Na exportação gUFO isso
vira uma definição: `Conquistador ≡ Pessoa ⊓ ∃realizou.PrimeiraAscensao`.

---

## Passo 11 — O grau: `GrauV` e os três graus

**`GrauV`.** Uma enumeração de V0 a V13 em que a ordem de declaração é a
ordem de dificuldade. A ordem é o que permite perguntar "entre V3 e V5".

**Por que o grau não é uma qualidade do boulder.** Uma qualidade (como a
altura) é intrínseca e medida. O grau é uma **avaliação social**: alguém
propõe, outros concordam ou discordam, o guia publica, e a próxima edição pode
revisar. A ontologia distingue três graus, cada um onde nasce:

| Grau | Onde está | Quem dá |
|---|---|---|
| Proposto | `PrimeiraAscensao.grauProposto` | O conquistador, na FA |
| Sugerido | `Repeticao.grauSugerido` | Cada repetidor, se quiser |
| Da ficha (consenso) | `FichaDoBoulder.grau` | Uma edição do croqui |

Comparando o proposto com o atribuído, sai o *upgrade* ou *downgrade*.
Contando as sugestões, sai quantas repetições confirmam ou contestam a FA.

---

## Passo 12 — O croqui: `Croqui`, `FichaDoBoulder`, `FotoDoCroqui`, `Marcacao`

**`Croqui`** (`kind`): o guia, um objeto de informação (UFO-C), publicado em
edições (`edicao`, `ano`). Cobre uma área (`cobre`). Tem dois tipos de
componente: fichas e fotos.

**`FichaDoBoulder`** (`kind`, componente do croqui): o trecho da edição dedicado
a um boulder ("Jaca com Mel - V0 / Saída de agarra boa e vira na direita /
(Treme Treme, 2023)"). A ficha `descreve` um boulder e tem o `grau` que essa
edição lhe dá:

- para um boulder consolidado, é o grau de consenso;
- para um projeto, uma estimativa ou nenhum (`[0..1]`).

Como cada edição tem suas fichas, a 2ª edição que revisar um grau não apaga a
1ª: o histórico de graus permanece.

*Por que ficha, e não um relator entre boulder e croqui* (como numa versão
anterior deste modelo): um relator, na UFO, é fundado numa relação social
entre entidades, como um contrato ou um emprego. O croqui não se compromete
com nada; ele **afirma** algo, e o que contém essa afirmação é um trecho de
texto, um objeto de informação que é parte de outro.

**`FotoDoCroqui`** (`kind`, componente do croqui): uma foto que mostra blocos
(`mostra`).

**`Marcacao`** (`kind`, componente da foto): o traçado desenhado sobre a foto,
com um `numero`, que representa um boulder (`representa`). O número é da
marcação, e não do boulder, porque a numeração é um artifício de cada página e
muda entre fotos. A cor não é modelada: no croqui ela codifica a faixa de
grau, uma convenção gráfica dessa publicação.

---

## Passo 13 — O que o modelo não diz sozinho: restrições

Algumas regras do domínio não cabem na sintaxe de Tonto e ficam como
restrições de integridade (relatório, Seção 9). As principais:

- As agarras de um boulder são partes do bloco em que ele está.
- Um projeto não tem ascensões; um consolidado tem exatamente uma FA.
- Repetições são posteriores à FA, e a FA é posterior à abertura.
- Uma edição tem no máximo uma ficha por boulder.
- `derivaDe` não forma ciclos e só liga boulders do mesmo bloco.

Quando um croqui viola uma delas (dois graus para o mesmo boulder na mesma
edição, uma FA anterior à abertura), a ontologia transforma uma contradição do
texto em um erro detectável.

---

## Passo 14 — Como uma pergunta é respondida

Exemplo com a CQ03: *quais boulders do Complexo da Jaqueira têm grau entre V3
e V5?*

1. `Complexo da Jaqueira` → `blocos` → Bloco da Jaqueira, Bloco do Zumbi, Bloco
   do Musgo Verde.
2. Para cada bloco, os boulders que `estaEm` nele.
3. Para cada boulder, a `FichaDoBoulder` da edição mais recente do croqui que o `descreve`.
4. Filtrar os graus entre V3 e V5 na ordem de `GrauV`.

Exemplo com a CQ04: *o grau proposto diverge do consenso?*

1. `foiConsolidadoPor` → a `PrimeiraAscensao` → `grauProposto`.
2. A `FichaDoBoulder` da edição mais recente → `grau`.
3. Comparar na ordem de `GrauV`: maior é upgrade; menor, downgrade.

---

## Resumo das decisões

| # | Decisão | Em uma frase |
|---|---|---|
| D1 | Bloco ≠ boulder ≠ problema | A rocha, a linha e a linha com regra são três coisas. |
| D2 | Problema é `subkind` com regra `const` | A regra é parte da identidade da linha; critério: não decorre das agarras. |
| D3 | Boulder depende do bloco | Não muda de bloco. |
| D4 | Área e complexo são coletivos | Blocos são membros uniformes; bloco sem complexo continua na área. |
| D5 | Saída e virada são agarras | Permite "mesma saída de". |
| D6 | Descrição em texto | Como fazer, sem ontologia de movimento. |
| D7 | `derivaDe` | Famílias de linhas num bloco. |
| D8 | Projeto/consolidado são fases | A mesma linha muda de condição. |
| D9 | Abertura ≠ FA | Quem abre nem sempre encadena. |
| D10 | Papéis históricos | Ter feito uma FA não se perde. |
| D11 | Três graus | Proposto (FA), sugerido (repetição), da ficha (edição do croqui). |
| D12 | `GrauV` ordenado | Consultas por faixa. |
| D13 | Zona de queda é do boulder | Linhas do mesmo bloco caem em lugares diferentes. |
| D14 | Highball e travessia são `subkind`s, sem partição completa | Características permanentes; nem todo boulder se classifica. |
| D15 | Croqui com fichas e fotos; número na marcação, sem cor | O grau está na ficha; a numeração é da página; a cor é convenção gráfica. |
| D16 | Apelidos | Uma pessoa não vira duas. |
