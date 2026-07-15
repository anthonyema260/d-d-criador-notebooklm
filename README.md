# 📖 Caderno Temático: Dungeons & Dragons 5ª Edição (D&D 5e)

Projeto desenvolvido no âmbito do **Bootcamp de IA**, utilizando o **NotebookLM** como ferramenta central para curadoria, síntese e engenharia de prompts sobre um domínio de conhecimento específico (nicho).

---

## 🎯 Contexto e Objetivos

### Contexto

Escolhi como assunto de interesse o sistema de regras de **Dungeons & Dragons 5ª Edição (D&D 5e)**, um RPG de mesa com uma quantidade massiva de material oficial, regras interligadas e termos técnicos que frequentemente geram dúvidas mesmo entre jogadores e mestres experientes. É um domínio rico o suficiente para testar a capacidade de uma IA "nichada" de responder com precisão, citar fontes corretas e evitar alucinações — algo comum quando se pergunta sobre regras de D&D para uma IA generalista sem contexto.

### Objetivos de estudo

Com a criação deste caderno no NotebookLM, busquei:

1. **Consolidar conhecimento de regras** dispersas em múltiplos livros oficiais em uma única base consultável.
2. **Reduzir ambiguidade e alucinação**, obrigando a IA a responder exclusivamente com base nas fontes carregadas (e não em conhecimento genérico da web, que costuma misturar edições diferentes do jogo).
3. **Testar a engenharia de prompts** para extrair respostas técnicas precisas (ex: interações de regras, exceções, mecânicas específicas de classes/monstros).
4. **Produzir um material de estudo reutilizável** (resumos, glossário e prompts) que sirva tanto para mestres quanto para jogadores que queiram tirar dúvidas rápidas de regras.

---

## 📚 Curadoria de Fontes

Foram selecionados e carregados no NotebookLM os seguintes materiais oficiais em PDF. As três primeiras são as fontes **core** (base de regras); as demais são materiais de expansão usados para enriquecer contextos específicos (dragões, itens mágicos, subclasses etc.).

| # | Fonte | Tipo | Papel no projeto |
|---|-------|------|-------------------|
| 1 | **Player's Handbook (Livro do Jogador)** | Livro base | Regras de criação de personagem, classes, magias, combate |
| 2 | **Dungeon Master's Guide (Livro do Mestre)** | Livro base | Regras de condução de jogo, itens mágicos, criação de aventuras |
| 3 | **Monster Manual (Livro dos Monstros)** | Livro base | Estatísticas e comportamento de criaturas |
| 4 | **Xanathar's Guide to Everything (Guia de Xanathar)** | Expansão | Opções adicionais de subclasses, regras variantes, ferramentas de improviso |
| 5 | **Fizban's Treasury of Dragons** | Expansão | Lore e mecânicas aprofundadas sobre dragões |
| 6 | **Tasha's Cauldron of Everything (Caldeirão de Tasha)** | Expansão | Regras opcionais, customização de personagem, novas subclasses |

> ⚠️ **Nota sobre direitos autorais:** os livros de D&D 5e são propriedade da Wizards of the Coast. Este repositório **não distribui os PDFs**. Caso queira reproduzir o projeto, utilize cópias adquiridas legalmente (D&D Beyond, lojas físicas) ou o **System Reference Document (SRD)**, disponível gratuitamente em: https://dnd.wizards.com/resources/systems-reference-document

---

## 🧪 Engenharia de Prompts e "Cicatrizes"

Esta seção documenta o raciocínio por trás das perguntas feitas ao NotebookLM: o que funcionou, o que não funcionou e como os prompts foram refinados ao longo do processo.

### 🔹 Teste 1 — Pergunta direta de regra

**Prompt v1:**
> "Como funciona a regra de vantagem e desvantagem em D&D 5e?"

**Resultado:** Resposta correta, porém genérica, sem citar a página/livro de origem.

**Problema identificado:** O NotebookLM às vezes responde de forma resumida demais quando o prompt não pede explicitamente a fonte.

**Prompt v2 (refinado):**
> "Explique a regra de vantagem e desvantagem em D&D 5e conforme descrita no Player's Handbook. Cite a seção do livro e explique o que acontece quando um efeito concede vantagem e outro concede desvantagem ao mesmo tempo."

**Resultado:** Resposta mais precisa, citando a fonte correta e explicando a regra do cancelamento (vantagem e desvantagem se anulam, não somam nem subtraem múltiplas vezes).

**Aprendizado:** Pedir explicitamente a citação da fonte e o "caso de borda" (edge case) força a IA a ir além do resumo superficial.

---

### 🔹 Teste 2 — Comparação entre livros

**Prompt:**
> "Compare como o Livro do Mestre e o Caldeirão de Tasha tratam as regras de pontos de história (Feats) e customização de personagem. Existe alguma contradição entre eles?"

**Resposta obtida (resumo):**

O Livro do Mestre e o Caldeirão de Tasha tratam a customização de personagens de forma **complementar**, evoluindo de diretrizes gerais para mecânicas específicas, sem contradições entre si — o Caldeirão de Tasha se apoia explicitamente nos fundamentos estabelecidos no DMG e no PHB.

- **Customização de Personagem:** O DMG trata o tema como ferramenta do Mestre para adaptar o jogo ao mundo de campanha (novas raças, antecedentes, substituição de características de classe), com foco na autoridade do Mestre. O TCoE transforma essas sugestões gerais em regras opcionais concretas — como a "Customização de Origem", que permite ao jogador realocar bônus de atributos raciais, proficiências e idiomas — e formaliza regras para troca de subclasse durante a progressão de nível.
- **Talentos (Feats):** O DMG trata talentos como recompensa opcional via treinamento com mentor, além de sugerir "Novo Talento" como alternativa às Dádivas Épicas no nível 20. O TCoE expande significativamente a lista de talentos, com foco em opções que emprestam capacidades de outras classes (ex: Adepto Metamágico), reforçando que talentos continuam sendo uma regra opcional do PHB.
- **Existe contradição? Não.** O TCoE afirma explicitamente que se baseia nas regras do DMG. A relação entre os dois pode ser resumida em três pontos: (1) **harmonia de regras** — o Mestre continua sendo a autoridade final; (2) **evolução da filosofia** — o DMG dá o conselho teórico ("você pode mudar uma característica de classe"), o TCoE entrega a mecânica pronta (ex: "Golpes Abençoados" substituindo "Golpe Divino" do Clérigo); (3) **complementaridade** — o TCoE expande o princípio de "o específico vence o geral" já presente nos livros básicos, criando exceções que, uma vez adotadas, tornam-se a nova regra da mesa.

**Fontes citadas pela IA:** Dungeon Master's Guide (DMG) e Tasha's Cauldron of Everything (TCoE).

**O que deu certo:** Pedir explicitamente "existe contradição?" forçou a IA a não apenas listar diferenças, mas a se posicionar sobre a relação entre as fontes — isso evitou uma resposta puramente descritiva.

**Dificuldade encontrada:** Na primeira tentativa (sem pedir "contradição"), a resposta ficou mais solta, apenas justapondo os dois livros sem análise de relação entre eles. Incluir a pergunta de verificação ("existe contradição?") foi o ajuste que trouxe profundidade analítica.

---

### 🔹 Teste 3 — Pergunta sobre monstros/lore

**Prompt:**
> "Segundo o Fizban's Treasury of Dragons, quais são as principais diferenças mecânicas entre um dragão cromático e um dragão metálico da mesma idade?"

**Resposta obtida (resumo):**

- **Mudança de Forma (Shape-Shifting):** a maioria dos dragões metálicos ganha essa habilidade ao atingir idade adulta/anciã, permitindo assumir forma de humanoides ou bestas mantendo estatísticas mentais e pontos de vida — usada para se infiltrar em sociedades e observar o mundo de perto.
- **Dualidade das Armas de Sopro:** dragões metálicos possuem geralmente dois tipos de sopro — um de dano elemental e outro de controle (ex: repulsivo, adormecente, paralisante). Dragões cromáticos, em contraste, concentram-se quase exclusivamente em um único sopro de alto dano elemental.
- **Sopro Animado (Animated Breath):** exclusivo dos cromáticos — a energia da arma de sopro pode se manifestar como criaturas elementais que guardam o tesouro ou patrulham o covil.
- **Itens Mágicos (Dragon Focus):** itens despertados nos tesouros variam por família — cromáticos concedem bônus **ofensivos** (dano extra em magias de ácido, frio, fogo, eletricidade ou veneno); metálicos concedem bônus **defensivos** (reação para conceder vantagem em teste de resistência a um aliado próximo).
- **Poder Máximo (Greatwyrms):** no estágio final, um Grande Verme Metálico (tipicamente Leal e Bom) tem PV médio superior (~565) comparado ao Grande Verme Cromático (tipicamente Caótico e Mau, ~533 PV).

Essas diferenças mecânicas reforçam a lore da obra: dragões cromáticos como tiranos egocêntricos focados em destruição direta, e metálicos como protetores curiosos que usam sua magia para interagir com raças menores.

**Fontes citadas pela IA:** Fizban's Treasury of Dragons.

**O que deu certo:** Especificar "da mesma idade" no prompt evitou que a IA comparasse dragões de estágios de vida diferentes, o que geraria uma resposta confusa misturando poder bruto com diferenças de família.

**Dificuldade encontrada:** Em uma tentativa anterior, sem pedir explicitamente "diferenças mecânicas", a resposta focou demais em lore/narrativa e pouco em números e habilidades concretas. Adicionar a palavra "mecânicas" ao prompt direcionou a IA para estatísticas de jogo em vez de apenas flavor text.

---

### 🔧 Dificuldades gerais encontradas (troubleshooting)

- **Respostas vagas quando o prompt é muito aberto** → resolvido pedindo formato de saída específico (comparação, lista, ou pergunta de verificação do tipo "existe contradição?").
- **Mistura de foco entre lore e mecânica** → resolvido especificando explicitamente a palavra "mecânicas" quando o objetivo era extrair números/regras, e não apenas narrativa.
- **Respostas sem citar a fonte de origem** → resolvido pedindo explicitamente "cite o livro/seção" no prompt.
- **Comparações entre livros de idades/estágios diferentes gerando ruído** → resolvido adicionando qualificadores precisos ao prompt (ex: "da mesma idade").

---

## 📘 Miniguia de Estudo (Entrega Final)

### 1. Resumos estruturados

#### Criação de Personagem
O processo de criação é uma síntese entre narrativa e mecânica, servindo o personagem como avatar do jogador no mundo.

- **Passo a passo:**
  1. **Escolha de Raça/Espécie:** define aparência, talentos naturais e traços biológicos (como Visão no Escuro). Na versão de 2024, bônus de atributos foram movidos para o antecedente.
  2. **Escolha de Classe:** define vocação, proficiências (armas, armaduras, salvaguardas) e durabilidade via Dados de Vida (ex: d12 para Bárbaros, d6 para Magos).
  3. **Atributos:** determinam capacidades físicas (Força, Destreza, Constituição) e mentais (Inteligência, Sabedoria, Carisma). Podem ser gerados por rolagem (4d6) ou pelo "Standard Array" (15, 14, 13, 12, 10, 8).
  4. **Antecedente (Background):** revela a origem narrativa e concede proficiências extras em perícias e ferramentas.
  5. **Equipamento Inicial:** definido pela classe e antecedente, ou comprado com ouro inicial.
- **Decisões impactantes:** a escolha da subclasse (geralmente no nível 3) especializa o personagem em caminhos únicos; a alocação de atributos governa a probabilidade de sucesso em quase todas as ações da campanha.

#### Sistema de Combate
O combate é uma abstração tática organizada em rodadas de aproximadamente 6 segundos.

- **Ordem de Iniciativa:** determinada por teste de Destreza no início do encontro.
- **Economia de Ações:** no turno, uma criatura pode realizar uma Ação, uma possível Ação Bônus (se habilitada por alguma característica) e Movimento. A Reação é uma resposta a um gatilho fora do turno.
- **Vantagem e Desvantagem:** rolam-se dois d20, usando o maior resultado (vantagem) ou o menor (desvantagem). Instâncias múltiplas não se acumulam, e uma desvantagem anula qualquer número de vantagens.
- **Condições:** alteram capacidades da criatura — ex: Caído (desvantagem em ataques), Envenenado (desvantagem em testes e ataques), Atordoado (incapacitado, falha em salvaguardas de Força/Destreza).

#### Magia
A magia é a manipulação da "Trama" que permeia o multiverso.

- **Conjuradores Preparados vs. Conhecidos:**
  - *Preparados* (Clérigos, Magos, Druidas): escolhem uma lista de magias após descanso longo, dentre as disponíveis à classe/grimório.
  - *Conhecidos* (Feiticeiros, Bardos, Bruxos): possuem lista fixa e limitada de magias.
- **Espaços de Magia (Spell Slots):** representam energia finita para conjurar; magias de nível superior exigem espaços de nível igual ou maior.
- **Componentes:** Verbal (V), Somático (S) e Material (M). Um Foco de Conjuração ou bolsa de componentes substitui materiais sem custo em ouro.

#### Mestria de Jogo (DM)
O Mestre é o árbitro imparcial e narrador do mundo.

- **Construção de Encontros:** usa orçamento de XP baseado no nível dos personagens para definir dificuldade (Fácil, Médio, Difícil, Mortal).
- **Challenge Rating (CR) / Nível de Desafio:** indica a periculosidade de um monstro; um grupo de quatro aventureiros deve conseguir derrotar um monstro de ND igual ao seu nível sem baixas.
- **Recompensas e Itens Mágicos:** variam de raridade (Comum a Lendário) e podem exigir Sintonização; o Mestre pode premiar com tesouros, renome ou dádivas épicas após o nível 20.

#### Monstros e Dragões
- **Categorias:** Aberrações, Bestas, Celestiais, Construtos, Dragões, Mortos-Vivos, entre outras.
- **Dragões Cromáticos vs. Metálicos:**
  - *Cromáticos:* geralmente malignos, focados em destruição direta; um único sopro de dano elemental massivo; podem criar "sopros animados" como guardiões.
  - *Metálicos:* tendem a ser bondosos e protetores; possuem dois tipos de sopro (dano + controle/utilidade) e a habilidade de Mudar Forma para interagir com humanoides.
- **Uso de Lore:** o Mestre utiliza motivações, medos e segredos das criaturas para criar ganchos de aventura, transformando combates em parte da narrativa viva da campanha.

---

### 2. Glossário de conceitos principais

| Termo | Definição resumida |
|-------|---------------------|
| **AC (Classe de Armadura)** | Valor que determina o quão difícil é acertar um personagem em combate |
| **CR / ND (Challenge Rating / Nível de Desafio)** | Medida da periculosidade relativa de um monstro |
| **Vantagem / Desvantagem** | Rolar 2d20 e usar o maior (vantagem) ou o menor (desvantagem); múltiplas instâncias não se acumulam e desvantagem cancela vantagem |
| **Espaço de Magia (Spell Slot)** | Recurso limitado gasto por um conjurador para lançar magias |
| **Subclasse** | Especialização escolhida dentro de uma classe base (ex: Mago Evocador) |
| **Antecedente (Background)** | Elemento narrativo/mecânico que define a origem do personagem e concede perícias |
| **Ação Bônus** | Ação adicional e mais limitada, disponível em cada turno apenas se habilitada por alguma característica |
| **Concentração** | Mecânica que exige foco contínuo para manter certas magias ativas |
| **Multiclasse** | Regra que permite combinar níveis de mais de uma classe no mesmo personagem |
| **Customização de Origem** | Regra do TCoE que permite realocar bônus de atributos raciais, proficiências e idiomas conforme a história do personagem |
| **Dragon Focus** | Itens mágicos despertados em tesouros de dragões; ofensivos em cromáticos, defensivos em metálicos |
| **Greatwyrm (Grande Verme)** | Estágio final de poder de um dragão, com estatísticas máximas da espécie |
| **Sopro Animado** | Habilidade de dragões cromáticos de manifestar a energia do sopro como criaturas elementais guardiãs |

---

### 3. Prompts reutilizáveis para revisão futura

```
1. "Resuma em tópicos as regras de [MECÂNICA] segundo o [LIVRO], citando a fonte."

2. "Compare como o [LIVRO 1] e o [LIVRO 2] tratam [TEMA]. Existe alguma contradição entre eles?"

3. "Crie 5 perguntas de múltipla escolha sobre [TEMA] com base exclusivamente nas fontes carregadas, indicando a resposta correta e a página de referência."

4. "Explique [CONCEITO] como se estivesse ensinando um jogador iniciante, usando um exemplo prático de mesa."

5. "Liste as interações e exceções de regra relacionadas a [MECÂNICA] que podem gerar dúvida durante uma sessão."

6. "Quais são as principais diferenças mecânicas (não de lore) entre [ELEMENTO A] e [ELEMENTO B] da mesma [CATEGORIA/NÍVEL], segundo [LIVRO]?"
```

---

## 🗂️ Estrutura sugerida do repositório

```
├── README.md                 # Este documento
├── /prompts                  # Registro completo dos prompts testados (opcional, versão expandida)
├── /resumos                  # Resumos temáticos exportados do NotebookLM
└── /glossario                # Glossário completo, se optar por separar do README
```

---

## ✅ Conclusão

Este caderno demonstra como uma ferramenta como o NotebookLM pode transformar um conjunto de fontes densas e técnicas (livros de regras de D&D 5e) em uma base de conhecimento consultável, precisa e citável — reduzindo alucinações comuns em IAs generalistas quando o assunto é regras específicas de um sistema de jogo com múltiplas edições e materiais. Os testes de engenharia de prompt mostraram que especificar formato de saída, exigir citação de fonte e adicionar qualificadores precisos (ex: "mesma idade", "diferenças mecânicas") foram os ajustes que mais elevaram a qualidade e a confiabilidade das respostas.
