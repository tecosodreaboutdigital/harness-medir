*Leia em [English](TOOLS.md) · [Español](TOOLS.es.md).*

# Ferramentas e skills usadas neste projeto

Registro do que este projeto de fato instalou e usa, não só do que cita. Um projeto sobre engenharia de harness que não instrumentasse a própria criação seria só um argumento bonito. Este documento é a instrumentação.

Atualizado em 5 de outubro de 2026. Cresce a cada skill nova que entra em uso, nunca é reescrito por inteiro.

Uma forma legível por máquina desta mesma lista de skills instaladas, gerada a partir deste arquivo e de `sources/inventory.md`, vive em `toolkit.json`, ver `AGENTS.md`.

---

## Coleções de terceiro instaladas

Nove coleções, trinta e sete skills, todas MIT. Uma delas, o guia inspirado em Karpathy, declara MIT só no README e não tem arquivo LICENSE; a licença de cada coleção, como lida na origem, está na tabela de proveniência abaixo. Instaladas localmente em `.claude/skills/`, fora do controle de versão (ver `.gitignore`): rodam neste ambiente, mas o código de terceiro não entra no histórico público deste repositório. As nove são citadas como ficha no [guia compacto](harness-toolkit.html): as cinco primeiras desde 30 de agosto de 2026, as quatro mais recentes desde a rodada de 10 a 11 de setembro de 2026. Some `intake-briefing` e `milestone-loc-tokens-ai-ledger`, as skills próprias do projeto tratadas na próxima seção, e o ambiente tem 39 skills ativas ao todo.

| Coleção | Origem | Skills instaladas | Por que entrou |
|---|---|---|---|
| superpowers | [github.com/obra/superpowers](https://github.com/obra/superpowers) | 15, a coleção inteira (a décima quinta, `diagnosing-superpowers`, foi acrescentada em 5 de outubro de 2026) | É o padrão de regra inegociável mais bandeiras vermelhas que `STANDARDS.md` já adota como padrão de escrita de skill deste projeto |
| mattpocock/skills | [github.com/mattpocock/skills](https://github.com/mattpocock/skills) | 12, seleção curada | Skills de escrita, clarificação e handoff de sessão. O conjunto de engenharia de software da coleção (TDD, arquitetura de código, merge conflict, TypeScript) ficou de fora por não se aplicar a um projeto de conteúdo, ver a lista completa abaixo |
| c4-skills | [github.com/muthub-ai/c4-skills](https://github.com/muthub-ai/c4-skills) | 2, a coleção inteira | O modelo C4 e registro de decisão de arquitetura, relevante para a rodada de pesquisa da parte 3 |
| Guia inspirado em Karpathy | [github.com/multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | 1 | Guia comportamental contra erros comuns de LLM. Não é de fato do Karpathy, ver a ressalva completa em `sources/inventory.md` |
| ai-slop-cleaner | [github.com/yeachan-heo/oh-my-claudecode](https://github.com/yeachan-heo/oh-my-claudecode) | 1 | Fonte real da matriz de cinco regras de limpeza citada na seção Reforçar da parte 2 |
| humanizer | [github.com/blader/humanizer](https://github.com/blader/humanizer) | 1, a coleção inteira | Remove os tiques de prosa que soam a IA de um rascunho em inglês antes de ele se ramificar para português e espanhol. Nenhuma das outras oito coleções desta página chega a esse nível de detalhe, forma de frase e parágrafo, não vocabulário. Somada em 10 de setembro de 2026 a partir de uma lista de skills candidatas enviada por um leitor |
| Agent Skills for Context Engineering | [github.com/muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 3, de 18 | Um leitor apontou a arquitetura de harness de agente como uma lacuna real desta página. `harness-engineering`, `multi-agent-patterns` e `tool-design` fecham essa lacuna diretamente; as outras 15 skills (otimização de contexto, sistemas de memória, avaliação e mais) resolvem problemas adjacentes que este projeto não tem, ver a lista completa abaixo |
| ai-act-skill | [github.com/morellid/ai-act-skill](https://github.com/morellid/ai-act-skill) | 1, a coleção inteira | Checklist versionado, tarefa por tarefa, para as obrigações do AI Act europeu, já atualizado com o Digital Omnibus (Regulamento (UE) 2026/1744). As partes 3 e 4 já citam os artigos 12, 14 e 26 em prosa; esta é a primeira ferramenta do próprio kit deste projeto que transforma essa citação numa checagem executável |
| threat-modeling | [github.com/rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | 1, de uma coleção pessoal maior | Modelagem de ameaça baseada em STRIDE, com escopo em arquitetura de agente e revisão de segurança, não revisão pontual de diff. Instalação parcial: só a pasta desta skill entrou, não o resto do repositório |

---

## As trinta e sete skills, por coleção

**superpowers:** brainstorming, dispatching-parallel-agents, executing-plans, finishing-a-development-branch, receiving-code-review, requesting-code-review, subagent-driven-development, systematic-debugging, test-driven-development, using-git-worktrees, using-superpowers, verification-before-completion, writing-plans, writing-skills, diagnosing-superpowers.

**mattpocock/skills:** claude-handoff, grill-me, handoff, research, retro, teach, to-questionnaire, wait-what, writing-beats, writing-for-agents, writing-fragments, writing-shape.

**c4-skills:** adr-scribe, c4-model (a pasta de origem chama essa skill de `c4designer`, mas o próprio cabeçalho interno do `SKILL.md` declara o nome `c4-model`; renomeamos a pasta local para bater com o nome declarado).

**Guia inspirado em Karpathy:** karpathy-guidelines.

**ai-slop-cleaner:** ai-slop-cleaner.

**humanizer:** humanizer.

**Agent Skills for Context Engineering:** harness-engineering, multi-agent-patterns, tool-design. **Instalação parcial, dita com honestidade:** a coleção original tem 18 skills em `skills/` (17 quando esta instalação foi feita); copiamos só estas três pastas (`SKILL.md` mais os próprios `references/` e `scripts/`), porque as outras 15 (context-fundamentals, memory-systems, evaluation, self-improvement-loops e mais) resolvem problemas que este projeto não tem. `multi-agent-patterns` e `tool-design` carregam, cada uma, um pequeno auxiliar local em Python (`coordination.py`, `description_generator.py`); os dois usam só biblioteca padrão, auditados abaixo.

**ai-act-skill:** ai-act-skill. Instalação completa: `SKILL.md`, os seis arquivos de tarefa sob `tasks/`, e os trechos de referência e exemplos resolvidos que os sustentam. O `install.sh`, `uninstall.sh`, os scripts de release e os adaptadores entre ferramentas do próprio repositório original ficaram de fora: servem ao processo de empacotamento do autor, não à função desta skill dentro deste ambiente.

**threat-modeling:** threat-modeling. **Instalação parcial, dita com honestidade:** essa skill vive dentro de `rjmurillo/ai-agents`, uma coleção pessoal bem maior; só a pasta `threat-modeling` (`SKILL.md`, `references/`, `scripts/`, `templates/`) foi copiada. Os três scripts inclusos (`generate_threat_matrix.py`, `generate_mitigation_roadmap.py`, `validate_threat_model.py`) usam só biblioteca padrão, auditados abaixo.


**Proveniência, lida em cada origem em 2 de dezembro de 2026.** Nenhuma das nove origens está arquivada. As cópias instaladas nunca registraram o commit de que vieram, então o `SKILL.md` de cada skill foi comparado com a branch padrão da origem naquele dia (`build/check_upstream.py`, resultado em `sources/upstream.json`). "Diferem" quer dizer que a origem mudou depois de a skill ser instalada aqui; não há como saber quanto a cópia ficou para trás. Em 5 de outubro de 2026, depois da reinstalação registrada abaixo, as 39 skills instaladas (as 37 de terceiros e as duas próprias do projeto) eram idênticas às da origem. Na primeira leitura de 2 de dezembro, 23 eram idênticas e 16 diferiam: nos termos do `AGENTS.md`, essas 16 cópias estavam *atrás*. Com a confirmação do operador, foram reinstaladas no mesmo dia (ver o registro de uso real abaixo), e uma segunda leitura às 18:37 UTC achou as 39 idênticas. Uma origem mudou de licença: `rjmurillo/ai-agents`, onde mora a `threat-modeling`, passou de MIT para Apache-2.0 em 24 de novembro de 2026 (commit `161cf5a`). A cópia instalada aqui até 2 de dezembro foi tirada quando o repositório era MIT; a reinstalação de 2 de dezembro veio da origem já relicenciada, então a cópia em uso agora está sob Apache-2.0.

| Coleção | Licença na origem | Último commit na origem | SKILL.md instalado contra o da origem |
|---|---|---|---|
| superpowers | MIT | 2026-11-03 | 15 idênticas |
| mattpocock/skills | MIT | 2026-11-30 | 12 idênticas |
| c4-skills | MIT | 2026-04-26 | 2 idênticas |
| Guia inspirado em Karpathy | MIT declarada só no README, **sem arquivo LICENSE** | 2026-04-20 | 1 idêntica |
| ai-slop-cleaner | MIT | 2026-12-01 | 1 idêntica |
| humanizer | MIT | 2026-11-19 | 1 idêntica |
| Agent Skills for Context Engineering | MIT | 2026-11-27 | 3 idênticas |
| ai-act-skill | MIT | 2026-10-18 | 1 idêntica |
| threat-modeling | Apache-2.0 desde 24 de novembro de 2026 | 2026-12-02 | 1 idêntica |
---

## As skills próprias do projeto

`intake-briefing` é criada por este projeto, não instalada de terceiro. Vivia como subpasta aqui dentro até 30 de agosto de 2026, quando ganhou repositório próprio, público, MIT, no mesmo dia: [github.com/tecosodreaboutdigital/intake-briefing](https://github.com/tecosodreaboutdigital/intake-briefing) (renomeada de `levantando-briefing` mais tarde nesse mesmo dia, como parte da reestruturação para inglês primário). O harness-medir não guarda mais o conteúdo dela, só aponta para lá, no mesmo padrão que usa para apontar para as outras coleções desta página.

Ela também não estava ativa neste ambiente até esta rodada: `.claude/skills/`, que é de onde este harness descobre skills de projeto, só tinha as trinta de terceiro. Corrigido: uma cópia dela vive em `.claude/skills/intake-briefing/`, fora do controle de versão, trazida do repositório próprio.

**Risco assumido, dito com honestidade:** essa cópia local pode ficar para trás se o repositório da skill for editado sem que a cópia aqui seja atualizada. É o mesmo tipo de risco que aceitamos para as trinta e seis skills de terceiro, agora também para a nossa. Já aconteceu uma vez: o repositório ganhou `AGENTS.md`, `llms.txt`, `.claude-plugin/` e `briefings/`, mais uma seção `Installation` multiferramenta reescrita, em 31 de agosto de 2026, enquanto essa cópia local ainda carregava o retrato de 30 de agosto. Ressincronizada no mesmo dia; ver a própria seção `Instalação` do `README.md` para o detalhe multiferramenta que saiu dessa rodada.

**`milestone-loc-tokens-ai-ledger`**, a segunda skill própria do projeto, fecha o item 5 do `NEXT-STEPS.md`: generaliza o próprio motor de diário deste repositório (`build/generate_logbook_metrics.py`) para uma Agent Skill instalável, reutilizável por qualquer projeto, não só este. Construída entre 13 e 14 de setembro de 2026 a partir de duas rodadas de pesquisa e uma especificação de design (`docs/research-logbook-skill-extraction.pt.md`, `docs/research-agent-skill-install-paths.pt.md`, `docs/design-milestone-loc-tokens-ai-ledger.pt.md`), depois um plano de implementação de catorze tarefas que cresceu, com ganhos reais pelo caminho, até 34 commits: painel de preço ao vivo e editável, livro-razão de custo datado e multi-fonte, painel de fontes consultadas, e thumbnails autogeradas, nada disso no plano original. Pública, MIT, em [github.com/tecosodreaboutdigital/milestone-loc-tokens-ai-ledger](https://github.com/tecosodreaboutdigital/milestone-loc-tokens-ai-ledger), mesmo padrão do `intake-briefing`: `AGENTS.md`, `llms.txt`, `.claude-plugin/`, matriz de instalação multiferramenta verificada contra a documentação de cada fornecedor. Uma cópia vive em `.claude/skills/milestone-loc-tokens-ai-ledger/`, fora do controle de versão, mesmo risco assumido acima.

**A pergunta de design que o item 5 original levantou, fechada em vez de presumida:** essa skill deveria também redigir a prosa do marco, ou só calcular os números? Respondida pelo que de fato foi entregue, não por um memorando de decisão à parte: o motor computa uma linha por commit do git (palavras, linhas, tokens, custo), nunca uma narrativa curada de vários commits. Uma nota de decisão é opcional e de uma linha, escrita à mão em `notes.json`, nunca redigida automaticamente. Isso preserva a disciplina de não inflar que o próprio diário deste projeto já se impõe, e é também por isso que a tabela por commit desta skill é um artefato diferente e complementar ao `docs/logbook.html` de marcos curados à mão, não uma substituição direta dele.

**Uma correção ao próprio checklist de fechamento da especificação de design, achada ao integrar.** A seção 12 de `docs/design-milestone-loc-tokens-ai-ledger.pt.md` citava uma entrada em `sources/inventory.md` como parte de "integrar de volta." Conferido contra o precedente real que ela cita, o `intake-briefing`, antes de adicionar uma: `intake-briefing` nunca teve entrada em `sources/inventory.md`, a tabela "Tools and skills" daquele arquivo tem escopo só para citação de terceiro, ver as próprias linhas da tabela. Nenhuma entrada adicionada para `milestone-loc-tokens-ai-ledger` também, para ficar consistente com o padrão real, não com a suposição não conferida do plano.

---

## Auditoria antes de instalar

Aplicamos o próprio checklist do guia compacto, a seção "Antes de instalar qualquer coisa": ler o conteúdo, procurar instrução mandando o sistema buscar algo em rede externa, conferir a licença antes de decidir.

Uma varredura por padrões de rede ou execução (`curl`, `wget`, `fetch(`, `eval(`, `child_process`, `Invoke-WebRequest`) nas cinco fontes não encontrou nenhuma instrução automática de busca externa. Os únicos acertos foram um exemplo de código didático (um `fetch` simulado numa skill de teste do mattpocock/skills) e execução local legítima (`execFileSync` do superpowers, para renderizar um diagrama Mermaid em SVG, sem rede envolvida). Nenhuma das cinco fontes exigiu dependência externa não declarada para funcionar como skill isolada.

**Segunda rodada de auditoria, 10 de setembro de 2026.** Um leitor mandou uma lista de oito repositórios de skill candidatos e pediu uma comparação com esta página, mais uma busca por qualquer coisa que este projeto estivesse deixando passar em arquitetura de software, privacidade de dado e segurança da informação. Cinco agentes de fundo leram cada candidato diretamente (conteúdo bruto do arquivo, não o README de marketing) e cruzaram contra o que já estava instalado aqui. Dois dos oito já estavam cobertos: o guia inspirado em Karpathy já era exatamente essa mesma fonte, e uma skill de design de UI da lista batia com algo já ativo globalmente na máquina do operador, mas fora do escopo deste projeto. Quatro foram lidos e deixados de lado como só citação ou má escolha, incluindo um, Understand-Anything, que se instala com um comando `curl | bash` e traz um hook cujas próprias instruções mandam o agente não pedir confirmação ao usuário antes de agir, exatamente o padrão que este checklist existe para pegar. Os quatro restantes, humanizer, três skills do Agent Skills for Context Engineering, ai-act-skill e threat-modeling, passaram pela mesma varredura da primeira rodada (`curl`, `wget`, `fetch(`, `eval(`, `child_process`, `Invoke-WebRequest`, mais `requests`, `urllib`, `subprocess` e `os.system` para as três fontes que trazem Python). A varredura achou um acerto: `sandbox.exec()` dentro de um exemplo de código de estudo de caso em `references/architectural_reduction.md` do `tool-design`, citando o próprio benchmark isolado de um terceiro, não uma instrução que esta skill executa. Nenhuma fonte desta rodada exigiu chamada de rede não declarada para funcionar.

**A citação no guia compacto, feita na mesma rodada.** As cinco primeiras coleções foram instaladas e citadas em `harness-toolkit.html` na mesma sessão. Esta rodada separou os dois passos de propósito, para o operador decidir sobre a instalação primeiro, e depois escreveu as fichas de seis campos, nas três línguas, com o espelho em `build/` sincronizado: `humanizer` em Reforçar, o pacote de engenharia de contexto em Equipar, `threat-modeling` em Proteger e `ai-act-skill` em Governar. Este parágrafo continuou dizendo que a citação estava pendente por nove dias depois de ela estar feita, porque foi commitado no mesmo commit das próprias fichas; foi corrigido em 20 de setembro de 2026, conferindo cada documento publicado contra o repositório.

**Terceira rodada de auditoria, 5 de outubro de 2026.** `build/check_upstream.py` varre as cópias instaladas atrás de sinais e achou scripts em sete skills. Duas delas são marcadas por chamadas ligadas a rede e precisam ser lidas, não aceitas na confiança: o `brainstorming` do superpowers roda um pequeno servidor HTTP local para o seu acompanhamento visual (`scripts/server.cjs`), e o `engine/scrub.py` do `milestone-loc-tokens-ai-ledger` chama `socket.gethostname()` e nada mais de rede. Nenhuma skill instalada registra hooks nem declara dependências por manifesto. A varredura acha sinais; não prova a ausência deles.

---

## Aposentada

**impeccable**, aposentada em 20 de setembro de 2026 a pedido do operador. Entrou em 30 de agosto de 2026 como instalação só de documentação (`SKILL.md` e `reference/`, sem `scripts/`) e como a décima oitava ficha do guia compacto, em Inspecionar. A ficha saiu do guia compacto, de `sources/inventory.md` e de `toolkit.json`, e a cópia local saiu de `.claude/skills/`. O registro de adoção em `NEXT-STEPS.md` e no diário de bordo continua como foi escrito: são histórico, não estado atual.

---

## Uma observação sobre o ambiente

Duas dessas coleções, superpowers e o guia inspirado em Karpathy, já estavam disponíveis globalmente neste ambiente antes desta instalação, provavelmente via um plugin já configurado na máquina. Instalamos a cópia local do projeto mesmo assim, de propósito: o objetivo é que o trabalho deste projeto continue reproduzível em qualquer máquina que clone o repositório e instale as mesmas skills, sem depender do que está configurado globalmente numa máquina específica.

---

## Registro de uso real

Esta seção é o que separa "instalado" de "usado", e é a que mais vai crescer. Cada entrada nomeia a skill, o artefato que ela ajudou a produzir, e a data.

*Nenhum uso registrado no primeiro dia além da instalação em si, feita em 30 de agosto de 2026. Todo o trabalho deste projeto até aqui (o repositório, a reescrita do guia compacto, a tradução da parte 2, a reestruturação para inglês primário nos dois repositórios) foi feito com as ferramentas nativas do harness, sem nenhuma destas trinta skills.*

**`research`, 31 de agosto de 2026.** Usada diretamente, repetidamente, em escala real, nas duas rodadas de correção de citação do dia e na rodada posterior de pesquisa adversarial sobre as Partes 3 e 4: pesquisar uma afirmação contra fontes primárias reais e salvar os achados como um arquivo markdown, não um resumo de chat que desaparece quando a sessão termina. Se saiu bem toda vez, saída consistentemente bem fundamentada, salva num local sensato. Uma ineficiência real registrada em vez de escondida: a própria instrução de subir um agente de fundo soma uma camada redundante de delegação quando invocada de dentro de uma chamada que já é um agente de fundo. Agora citada por conta própria na seção Inspecionar do guia compacto, fechando a lacuna que o item 4 do `NEXT-STEPS.md` nomeou: estar instalada e auditada no nível da coleção não é a mesma alegação que estar individualmente verificada e citada.

**`milestone-loc-tokens-ai-ledger`, 20 de setembro de 2026.** O motor novo dela (`--enrich` e a prévia `--dry-run`, integrados nesse dia) foi levado aos projetos que a usam, e o `--enrich --dry-run` foi rodado em um deles: 14 dos 38 marcos seriam enriquecidos, nenhum recusado, custo gravado de US$97,7252 para US$101,7446, nada escrito. É o único uso real da skill registrado aqui, e foi em outro projeto. O diário deste repositório não roda o motor da skill, já que o pipeline dele é anterior e mantém o próprio `docs/assets/logbook-metrics.json`; o que foi portado para o `build/generate_logbook_metrics.py` no mesmo dia, congelar tokens por modelo e TTL de cache, um `--enrich` auditado, contagens congeladas por commit, é o princípio da skill reimplementado, não a skill executada. Os dois ficam separados de propósito, para esta entrada não afirmar mais uso do que houve.

**Reinstalação de doze skills e uma skill nova, 5 de outubro de 2026.** Classificação declarada antes de qualquer mudança, a partir de uma leitura ao vivo de cada origem: as quatro origens ativas e não arquivadas, MIT, e as cópias instaladas *atrás* delas (obra/superpowers último push em 27 de setembro de 2026, mattpocock/skills em 5 de outubro, blader/humanizer em 28 de setembro, rjmurillo/ai-agents em 5 de outubro). Com a confirmação explícita do operador, doze skills voltaram ao texto da origem (oito do superpowers, `retro` e `wait-what` do mattpocock/skills, `humanizer`, `threat-modeling`) em `~/.claude/skills` e no `.claude/skills` deste repositório onde cada uma existia, e `diagnosing-superpowers`, a décima quinta skill do superpowers, foi instalada nos dois. Mudanças de comportamento que vale conhecer: `executing-plans` agora significa executar o plano em linha na sessão atual, e não mais numa sessão separada com pontos de revisão, e `using-superpowers` ganha referências para outras ferramentas. As cópias anteriores foram guardadas numa pasta temporária fora do repositório antes da mudança. Nenhuma delas está registrada aqui como usada, e `diagnosing-superpowers` não rodou em nenhuma sessão.

**Reinstalação de dezesseis skills, 2 de dezembro de 2026.** Classificação declarada antes de qualquer mudança, a partir de uma leitura ao vivo de cada origem pela API do GitHub no mesmo dia: as sete origens ativas e não arquivadas, e as dezesseis cópias instaladas *atrás* delas (obra/superpowers com último commit em 3 de novembro de 2026, mattpocock/skills em 30 de novembro, Yeachan-Heo/oh-my-claudecode em 1º de dezembro, blader/humanizer em 19 de novembro, morellid/ai-act-skill em 18 de outubro, rjmurillo/ai-agents em 2 de dezembro, a milestone-loc-tokens-ai-ledger do próprio projeto em 5 de novembro). Uma licença mudou na origem: rjmurillo/ai-agents passou de MIT para Apache-2.0 em 24 de novembro de 2026. Com a confirmação explícita do operador, quinze skills voltaram ao texto da origem, no `.claude/skills` deste repositório e, para as sete do superpowers que também moram lá, em `~/.claude/skills`, e a `milestone-loc-tokens-ai-ledger` avançou por fast-forward de `2b6b07a` para `faaeab2`. Cada origem foi baixada para uma pasta temporária fora do repositório e lida antes de qualquer cópia, as cópias anteriores foram guardadas lá, e toda cópia foi uma sobreposição (todo arquivo da origem escrito, depois removidos os que a origem tirou), não uma exclusão, porque o Dropbox pode prender uma pasta no meio da troca. O escopo da instalação ficou o mesmo: a `humanizer` é só o `SKILL.md`, não os manifestos de plugin, o `package.json` ou o script de validação do repositório; a `ai-act-skill` é `SKILL.md`, `references/` e `tasks/`, não o `install.sh` nem os scripts de release; a `threat-modeling` vem de `.claude/skills/threat-modeling`, o mesmo caminho de antes, uma de sete cópias idênticas naquele repositório (a oitava, em `src/hermes`, difere). O que a auditoria leu no conteúdo novo: o `server.cjs` da `brainstorming`, que já abria um servidor local, mudou uma linha (uma substituição de texto mais segura), nada novo na rede; a `subagent-driven-development` ganhou sete arquivos de referência e `scripts/sdd-repo`, um ajudante curto em shell que só pergunta ao git qual é o diretório raiz da árvore de trabalho; as URLs novas no `generate_threat_matrix.py` da `threat-modeling` são links de referência no texto que ele escreve. Mudanças de comportamento que valem saber: a `writing-skills` moveu os arquivos de apoio para `references/`, a `systematic-debugging` tirou o registro de criação e quatro arquivos de teste de pressão, e a `brainstorming` trocou o prompt de revisor do documento de spec por um prompt de checagem do construtor. Uma segunda leitura às 18:37 UTC achou as 39 skills instaladas idênticas às origens. Nenhuma delas está registrada como usada aqui ainda.

---

## Onde isso aparece

Rodapé de `harness-p1.html`, `harness-p2.html` e `harness-toolkit.html`, nos três idiomas onde a peça é trilíngue. E no [diário de bordo](docs/logbook.html), trilíngue, com o detalhamento por marco, gerado a partir do git e do registro real de uso da sessão, nunca editado à mão.
