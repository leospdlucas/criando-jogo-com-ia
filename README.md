# Criando um jogo do zero com o "Claudio" | Eldervora: Além dos Reinos Perdidos

Repositório oficial do projeto: [`https://github.com/leospdlucas/criando-jogo-com-ia.git`](https://github.com/leospdlucas/criando-jogo-com-ia.git)

---

## 1. Tema e Objetivo do Projeto

**Tema:** Eldervora: Além dos Reinos Perdidos é um RPG de sobrevivência em mundo aberto que estou desenvolvendo sozinho, do zero, com apoio de IA. Ele começa single-player, em 3D low-poly estilizado, para PC via Steam. A engine é a **Godot 4.x**, com **GDScript tipado**.

**Objetivo:** Criar uma propriedade intelectual própria e original. Isso inclui identidade visual, universo, civilizações perdidas, ruínas, puzzles arqueológicos, um sistema de blueprints, base com automação e criaturas domesticáveis, começando pelo **Fyrn**. O caminho é planejar com estrutura, entregar um MVP enxuto e só depois crescer até um produto com potencial comercial.

---

## 2. Fontes Utilizadas no Notebook

### 2.1 Vídeos de criadores do YouTube (escolhidos por mim)

Escolhi estes vídeos porque os criadores trabalham com desenvolvimento de jogos e mostram o uso de IA na prática, inclusive rodando seu jogo criado com IA e outros que já publicaram na Steam.

- **O Jeito CERTO de Criar JOGOS com IA (Poucos Ensinam Assim)**, de Azevedo Academy
- **Como Criar Jogos BONS com IA SEM GASTAR NADA!**, de MagmaDev
- **Criar jogos com IA ficou ABSURDO! (Claude Code com 49 agentes)**, de Matheus Battisti (Hora de Codar)
- **Usei IA para criar o JOGO que eu SEMPRE QUIS JOGAR (Unreal 5.8 + Tripo 3D)**, de Eduardo Bomerich (Manual de Criação)
- **Estou criando um jogo 3D com IA sem saber programar**, de Late Shift Lab
- **ASSISTA ANTES DE FAZER SEU JOGO e me agradeça depois.**
- **Como Criar JOGOS Com IA do ZERO em 2026**
- **Criei jogos com IA: quanto ganhei na Steam? (números reais)**
- **MILHARES de ASSETS GRÁTIS para Seu JOGO! (Lista Completa)**
- **How to Take Notes with NotebookLM Full Guide 2027**

### 2.2 Documentos de planejamento do próprio projeto

- `DocMestrePlanejamentoEldervora.txt` (Documento-Mestre v0.3)
- `DocMestrePlanejamentoEldervora_v04_incorporar.txt` (Atualização de Planejamento v0.4)
- `ATUALIZAÇÃO TÉCNICA v05.txt` (Atualização Técnica v0.5)
- Nota do usuário: `Instrução para o NotebookLM usar no deep search`

### 2.3 Fontes do Deep Search sobre o próprio notebook

Estas entraram para responder outra pergunta: como usar o Gemini Notebook (NotebookLM) direito. Elas cobrem quatro coisas. A primeira é como ele funciona como um "segundo cérebro" fechado, que só responde com base nas fontes carregadas (arquitetura RAG). Depois, como escrever Instruções Personalizadas dentro do limite de 10.000 caracteres. Também tratam de prompts fechados, que obrigam o notebook a citar de onde tirou cada resposta. E mostram como encaixar o agente Deep Research nas Notas do Usuário.

- `Arquitetura e Integração Operacional do Deep Research e Instruções Personalizadas no Gemini Notebook`
- `Add or discover new sources for your notebook - Computer - Google Help`
- `NotebookLM adds Deep Research and support for more source types - Google Blog`
- `6 ways to use NotebookLM to master any subject - Google Blog`
- `Gemini Notebook | AI Research Tool & Thinking Partner`
- `Google Notebook LM` e `Google Notebook LM - Tutorial`
- `An Introductory Guide to Google NotebookLM's New Feature: 'Deep Research'｜TechSage`
- `The Google AI Tool Guide: NotebookLM, Deep Research & More`
- `NotebookLM Tips & Tricks (2026): 7 Power User Workflows - Shareuhack`
- `NotebookLM tutorial: the complete 2026 guide - Tandem`
- `NotebookLM: A Guide With Practical Examples - DataCamp`
- `What Is NotebookLM? Features and How to Use It in 2026 - DigitalOcean`
- `15 NotebookLM Prompts That Actually Work (Copy, Paste, Done)`
- `33 NotebookLM Prompts (Now Gemini Notebook): Copy-Paste | Prompt Architects`
- `NotebookLM Prompts: 30 Proven Systems for Research, Study, and Strategy | Sourclip`

---

## 3. Como o Notebook Deve se Comportar

A nota **`Instrução para o NotebookLM usar no deep search`** define as regras:

- **Papel:** responder como a equipe inteira de um estúdio AA/A. Isso inclui Game Director, Game Designer sênior e técnico, programador, especialista em IA para jogos, designer de personagens e criaturas, Level Designer, World Builder e especialistas em sobrevivência, multiplayer, otimização e publicação indie.
- **Originalidade:** Palworld, Ark: Survival Evolved, Valheim e outros survival RPGs servem só como referência de gênero e de mecânicas gerais. Nada de copiar personagens, criaturas, designs, mapas, nomes, animações ou qualquer elemento protegido.
- **Rigor técnico:** pesquisar a fundo, inclusive em outros idiomas, mas responder sempre em PT-BR. Documentação oficial e fontes primárias vêm primeiro. O notebook não inventa dado técnico nem vende opinião como fato, cita as fontes e separa o que é comprovado, o que é recomendação e o que é hipótese.
- **Escopo:** preferir soluções modulares, que aguentem crescer e sejam sustentáveis. Tópico técnico não deve ser simplificado demais, e sistema complexo só entra com o custo justificado.
- **Segundo cérebro:** concentrar pesquisa, síntese e documentação num lugar só, a serviço do projeto no GitHub.

---

## 4. Histórico de Perguntas, Respostas e Fontes

### Pergunta 1: "Como planejar e estruturar um jogo antes de usar a IA?"
- **Resposta:** Antes de abrir qualquer IA, escrever um esboço do conceito e do escopo (gênero, mecânicas, câmera, estilo de arte, online ou offline) e um GDD que defina o MVP. Depois vem a pesquisa visual, com moodboard e um documento de direção de arte. A organização anda junto: pastas separadas para assets e um "cofre de contexto" no Obsidian, com arquivos `.md` interligados e um registro de testes de regressão. Só então o trabalho é quebrado em um Game Brief e em tarefas pequenas por área, e aí sim se gera código.
- **Fontes:** *O Jeito CERTO de Criar JOGOS com IA (Poucos Ensinam Assim)*, *Como Criar Jogos BONS com IA SEM GASTAR NADA!*, *Criar jogos com IA ficou ABSURDO! (Claude Code com 49 agentes)* e a nota *Instrução para o NotebookLM usar no deep search*.

### Pergunta 2: "Como estruturar o GDD do jogo"
- **Resposta:** Em quatro pilares. A visão geral abre o documento, com proposta de valor, público-alvo, formato, pilares de design e o gancho. Nas mecânicas ficam core loop e loops secundários, progressão, economia interna, curva de dificuldade e condições de vitória e derrota. A direção de arte ganha um moodboard organizado por tópicos e paletas. E o escopo do MVP fecha a lista, quebrado em Game Brief e tarefas menores, com tudo dividido em arquivos `.md` interligados no Obsidian.
- **Fontes:** Nota *Instrução para o NotebookLM usar no deep search*, *O Jeito CERTO de Criar JOGOS com IA (Poucos Ensinam Assim)*, *Como Criar Jogos BONS com IA SEM GASTAR NADA!* e *Criar jogos com IA ficou ABSURDO! (Claude Code com 49 agentes)*.

### Pergunta 3: "Como detalhar as mecânicas de sobrevivência no GDD?"
- **Resposta:** O primeiro bloco reúne as necessidades vitais e as condições do ambiente: saúde, energia, resistência, fome, sede, temperatura, descanso e clima. Depois vem o ciclo de coleta, refino e crafting, com receitas, bancadas, árvore tecnológica, equipamentos e economia interna. As criaturas entram ligadas à automação e à manutenção da base. Cada parte é escrita em `.md` modular, com especificações de interface objetivas para o agente de IA.
- **Fontes:** Nota *Instrução para o NotebookLM usar no deep search* e *O Jeito CERTO de Criar JOGOS com IA (Poucos Ensinam Assim)*.

### Pergunta 4: "Quais ferramentas de IA usar para criar as criaturas?"
- **Resposta:** O fluxo tem três etapas. Começa no conceito 2D e nas imagens de referência (Nano Banana Pro, Gemini gratuito, ChatGPT Image 2.5 para 2D e pixel art, e Google Flow). Em seguida vem o modelo 3D, gerado a partir da imagem ou de forma procedural: Tripo 3D, que exporta `.GLB` e tem Smart Mesh; Tent High 3D como alternativa gratuita; ou geração procedural por código ou no Blender. O acabamento é no Blender, onde a malha é ajustada, com rigging gratuito no Akig ou no Mixamo e animações do Mixamo ou do Quaternius.
- **Fontes:** *Usei IA para criar o JOGO que eu SEMPRE QUIS JOGAR (Unreal 5.8 + Tripo 3D)*, *Estou criando um jogo 3D com IA sem saber programar*, *Como Criar Jogos BONS com IA SEM GASTAR NADA!* e *O Jeito CERTO de Criar JOGOS com IA (Poucos Ensinam Assim)*.

### Pergunta 5: "Como estruturar o escopo do MVP para o jogo?"
- **Resposta:** Achar o menor produto jogável que já prove se o jogo é divertido. Isso significa mapa pequeno, coleta, crafting básico, construção de base, criaturas originais que podem ser domesticadas e trabalham na base, combate, um chefe e progressão inicial. Critérios de corte seguram o escopo dentro do que dá para fazer. O avanço acontece em camadas (Protótipo, Vertical Slice e Produção), cada uma dividida em Game Brief e tarefas pequenas.
- **Fontes:** Nota *Instrução para o NotebookLM usar no deep search*, *O Jeito CERTO de Criar JOGOS com IA (Poucos Ensinam Assim)* e *Criar jogos com IA ficou ABSURDO! (Claude Code com 49 agentes)*.

### Pergunta 6: "Como estruturar o GDD no Obsidian para os agentes de IA"
- **Resposta:** Manter o diretório do projeto separado da pasta do "cofre de contexto", que fica ligada a um Vault do Obsidian. O GDD vira vários `.md` interligados por tópico ou feature: contexto geral, mecânicas, evolução e um índice de bugs e testes de regressão. O agente de código recebe os dois caminhos. Quem preferir pode manter os `.md` de memória direto no repositório (`agents.md` ou `claude.md`).
- **Fontes:** *O Jeito CERTO de Criar JOGOS com IA (Poucos Ensinam Assim)* e *Como Criar Jogos BONS com IA SEM GASTAR NADA!*.

### Pergunta 7: Análise do `DocMestrePlanejamentoEldervora` (v0.3) e das tecnologias escolhidas
- **Resposta:** A stack foi validada (Godot 4.x, GDScript tipado, `Resource`s, FSM, Blender, Krita, Audacity e Git/GitHub), e o recorte enxuto do MVP também: 1 bioma, 1 ruína, 1 puzzle, 1 blueprint, o Fyrn e 1 estação. Quatro pontos precisavam de atenção antes de codificar. Era preciso desdobrar o documento nos arquivos de `docs/`, transformar em regra concreta o inventário, a interação com o Fyrn e os atributos de sobrevivência, escalonar as 13 animações do Fyrn e formalizar o `TDD.md` e o `TASKS.md` das Fases 1 e 2.
- **Fontes:** `DocMestrePlanejamentoEldervora.txt`.

### Pergunta 8: Revisão do `DocMestrePlanejamentoEldervora_v04_incorporar` (v0.4)
- **Resposta:** A v0.4 resolveu os quatro pontos: estrutura `docs/` com 12 arquivos, inventário de 20 slots em grade 5×4, fluxo do Fyrn na estação térmica, só Saúde e Resistência no MVP, animações escalonadas e `TDD.md`/`TASKS.md` das Fases 1 e 2. Sobraram quatro ajustes operacionais: `InputMap`, escopo mínimo da HUD com um `test_interactable`, `NavigationRegion3D` já na Fase 2 e uma Fase 0 para preparar o Git e a pasta `docs/`.
- **Fontes:** `DocMestrePlanejamentoEldervora_v04_incorporar.txt`.

### Pergunta 9: Revisão da `ATUALIZAÇÃO TÉCNICA v05` (v0.5)
- **Resposta:** A v0.5 fechou todos esses ajustes (`InputMap`, `hud.tscn` + `test_interactable.tscn`, `NavigationRegion3D` + `NavigationMesh`, e Fase 0 com `.gitignore` e `AGENTS.md`). Ficou uma pendência: a numeração dos IDs não bate entre a v0.4 e a v0.5, e isso precisa ser reconciliado quando o `TASKS.md` for consolidado. O próximo passo é executar a Fase 0.
- **Fontes:** `ATUALIZAÇÃO TÉCNICA v05.txt` e `DocMestrePlanejamentoEldervora_v04_incorporar.txt`.

---

## 5. Link do Notebook Compartilhado

- **Link do notebook:** `https://notebook.google.com/notebook/bd912de2-9684-4b91-87cf-55f5e4d59669`
