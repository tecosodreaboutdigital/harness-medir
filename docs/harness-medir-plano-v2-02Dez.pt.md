# `harness-medir`: plano de ação de atualização, versão 2

**Versão do plano:** 0.2, rascunho aberto a novas indicações, 2 de dezembro de 2026. A 0.2 acrescenta o paper arXiv:2604.21003, o estudo HarnessTax (Berkeley e Arena) e a leitura de Tunguz, o paper *What Does a Harness Buy?*, o repositório ECC e uma nova leitura do holdfast (seções 2.2, 3.11, TK.07 e TK.08).
**Repositório:** `tecosodreaboutdigital/harness-medir`, commit `9e3610f` (6 de outubro de 2026). `STATUS.md` está datado de 20 de setembro de 2026.
**Relação com a especificação anterior:** este plano complementa `docs/harness-medir-mudancas-consolidadas 05Out.md` (147 mudanças, nove ondas fechadas em 5 de outubro, exceto os itens retidos no item 7 de `NEXT-STEPS.md`). Nada do que foi fechado ali é reaberto aqui, salvo quando dito.
**Onde salvar no repositório:** `docs/harness-medir-plano-v2-02Dez.pt.md`, e registrar como item 8 de `NEXT-STEPS.md` nas três línguas.
**Repositórios afetados:** `harness-medir` (principal), `intake-briefing` (itens SPC.01 e SPC.04) e `vdse` (só o item VDS.05, fora deste repositório).

**Método desta revisão:**
- **Repositório.** Clonado com histórico completo. Lidos `README`, `STATUS`, `NEXT-STEPS`, `TOOLS`, `STANDARDS`, `AGENTS.md`, `CLAUDE.md`, `.claude/settings.json`, `toolkit.json` e o `SKILL.md` da `intake-briefing`. A cobertura de cada tema novo foi conferida por busca nas páginas publicadas, no playbook e no `toolkit.json`.
- **VDSE.** Lidas as páginas do site (Framework, Playbook, Maturidade, Procedimentos) e o catálogo `VDSE-casos-reais-faca-evite.md`, segunda revisão, de 1º de dezembro de 2026.
- **Fontes.** Cada fonte nova foi aberta no próprio endereço em 2 de dezembro de 2026. Os dois papers do arXiv foram lidos no resumo; o SoL-Pi também no PDF. Os posts do X foram lidos no navegador, sem login. As contagens de estrelas vêm das páginas do GitHub, porque a API do GitHub não estava disponível nesta sessão.
- **Status das fontes.** Mesma convenção do projeto: **V** (lida na fonte primária), **P** (confirmada por fonte secundária ou só no resumo), **N** (não verificada, nunca citada com link).

---

## Como usar este documento

Cada mudança tem:
- um identificador, como `[R.01]`;
- uma prioridade: **A** alta, **M** média, **B** baixa;
- os arquivos afetados;
- o que mudar, o porquê e a fonte.

Quando a mudança é texto novo de artigo, o texto proposto vem em inglês, pronto para colar no corpo EN (`build/body_*_en.html`), porque o projeto escreve primeiro em inglês e depois traduz (decisão de 30 de agosto de 2026). Os textos propostos são rascunhos. A redação final é do autor.

Itens marcados **[D]** pedem uma decisão do autor antes de executar. Estão reunidos na seção 5.

Fluxo de cada rodada, o mesmo da especificação de 5 de outubro:
1. corpo EN;
2. corpos PT e ES;
3. script de build;
4. `python build/check_all.py` (e o hook de Stop);
5. regeneração do diário de bordo;
6. registro em `STATUS` e `NEXT-STEPS`, nas três línguas.

Regras para todo texto novo:
- sem travessão e sem en dash;
- ortografia britânica no EN;
- sem "genuinely", "honestly" ou "simply";
- sem lista onde o texto deve argumentar;
- fonte primária aberta antes de qualquer citação;
- "harness" e "MEDIR" nunca são traduzidos.

| Prefixo | Tema | Passo do MEDIR |
|---|---|---|
| R | Protocolo de Reforçar | R |
| ECO | Economia do harness | E, I |
| DLG | Padrões de delegação e verificação | D, I |
| MEM | Memória do agente | E, R |
| SPC | Entrevista, spec e controles determinísticos | M, I |
| VDS | Ponte com o VDSE | todos |
| SEC | Normas e segurança | E, D |
| TK | Guia compacto, skills e TOOLS.md | todos |
| SRC | Fontes e inventário | n/a |
| HTX | Custo do harness e evidência empírica | I, R |
| PND | Pendências e higiene | n/a |

---

## Sumário

1. Diagnóstico: onde o MEDIR está e o que falta
2. As fontes novas: o que são, limites e como citar
3. Mudanças por tema
4. Plano de execução em ondas e checklist
5. Decisões que pedem o autor
6. O que não fazer
7. Fila aberta para novas indicações
8. Fontes

---

## 1. Diagnóstico: onde o MEDIR está e o que falta

### 1.1 O que existe hoje

| Peça | Situação em 2 de dezembro de 2026 |
|---|---|
| Quatro partes, glossário, fontes, guia compacto, playbook | Trilíngues, publicados no GitHub Pages. Cerca de 141 mil palavras, segundo o último retrato do diário de bordo. |
| Skills de terceiros | 37 skills em nove coleções, todas MIT. A última verificação de origem foi em 5 de outubro de 2026 (`sources/upstream.json`). |
| Skills próprias | `intake-briefing` e `milestone-loc-tokens-ai-ledger`. |
| Sensores do próprio repositório | `build/check_all.py` com dez verificações, hook de Stop e GitHub Actions. |
| `CLAUDE.md` | Uma linha: `@AGENTS.md` (9,7 KB carregados em toda sessão). |
| Último commit e status | Commit `9e3610f` de 6 de outubro de 2026. `STATUS.md` de 20 de setembro de 2026. |
| Ligação com o VDSE | O VDSE cita o MEDIR em três pontos (Framework, Playbook, Procedimentos). O MEDIR não cita o VDSE em nenhum arquivo. |

### 1.2 Três lacunas estruturais

1. **O passo R não tem procedimento.** O texto o define como princípio ("a falha vira mudança permanente no ambiente"). Não existe protocolo, modelo de registro nem critério de aceite de uma mudança no harness. O paper Self-Harness, que o autor identificou como fundamento do R, não aparece em nenhum arquivo.
2. **O passo D não tem critério de escolha de padrão.** Não há tabela que diga quando usar um agente só, quando separar construtor e verificador, quando dividir em frentes de trabalho, quando rodar N tentativas ou quando usar um painel de revisores. A Parte 4 cita a Google Research em uma linha.
3. **Não há ponte com o VDSE.** Faltam três coisas:
   - os oito casos de agentes e cadeia de suprimento do catálogo do VDSE (C23 a C30);
   - a correspondência entre as faixas N0 a N3 e os cinco níveis de maturidade do VDSE;
   - a correspondência entre os seis POPs e os modelos do playbook.

### 1.3 Quatro lacunas complementares

1. **Memória.** A Parte 2 já diz que a conversa não é o sistema de registro e já cita quatro modelos de governança de memória. Falta a hierarquia de camadas e os modos de falha que a Anthropic publicou em novembro de 2026.
2. **Economia por passo.** O custo aparece no nível de portfólio, como custo por tarefa concluída (Parte 4). Não aparece como propriedade de decisões concretas do harness.
3. **Controles determinísticos e não determinísticos.** A divisão entre guias e sensores da Parte 2 tem agora uma formulação oficial do Claude Code que a confirma e a torna operacional.
4. **Normas de desenvolvimento seguro.** Faltam os controles 8.25 a 8.33 da ISO/IEC 27002:2022, que a matriz de Procedimentos do VDSE já usa, e o exemplo do Supabase (RLS e `service_role`) como permissão fora do modelo.
5. **Evidência empírica sobre o efeito do harness (versão 0.2).** A Parte 1 cita ganhos de acerto obtidos ao melhorar um harness (LangChain, +13,7 pontos; harness evoluído de 69,7% para 77,0% no Terminal-Bench 2). Os estudos de setembro a novembro de 2026 que comparam harnesses de produção maduros com o mesmo modelo encontram outra coisa:
   - o custo muda muito;
   - o acerto muda pouco, dentro do ruído de rodar de novo a mesma configuração.

   A série precisa distinguir os dois casos (HTX.01).

---

## 2. As fontes novas: o que são, limites e como citar

| ID | Fonte | Data | Status | O que traz |
|---|---|---|---|---|
| S1 | Zhang et al., *Self-Harness: Harnesses That Improve Themselves*, arXiv:2606.09498 (v3) | jun. 2026, v3 de 20 ago. 2026 | **P** (resumo lido; PDF a ler) | Ciclo de três estágios para o agente melhorar o próprio harness |
| S2 | Liu et al. (NVIDIA, NTU, MIT), *SoL-Pi: Recursively Scaling Auto-Research Loops for Efficient Agent Harness*, arXiv:2609.20519 | 17 set. 2026 | **V** (resumo e PDF) | Busca automatizada de mudanças no harness com critérios travados antes; quatro mecanismos de eficiência |
| S3 | Lance Martin, Anthropic, *The Components of Agent Memory* | 6 nov. 2026 | **V** | Hierarquia de memória, "dreaming", modos de falha, experimentos |
| S4 | Anthropic, *Best practices for Claude Code* (code.claude.com) | página viva, lida em 2 dez. 2026 | **V** | Entrevista para SPEC.md, revisão contra a spec, controles determinísticos e não determinísticos |
| S5 | YK Sugi, Google Cloud, *5 agent orchestration patterns backed by research*, artigo no X | 19 nov. 2026 | **P** (secundária para os estudos que cita) | Cinco padrões de orquestração com estudos e prompts |
| S5a | Khatua et al., *CooperBench*, arXiv:2601.13295 | jan. 2026 | **V** (resumo) | Dois agentes juntos têm em média 30% menos sucesso do que cada um sozinho |
| S5b | Kim, Liu et al., *Towards a Science of Scaling Agent Systems*, arXiv:2512.08296; versão publicada na *Nature Machine Intelligence*, doi:10.1038/s42256-026-01268-y | dez. 2025 (preprint) | **V** no arXiv; **P** na revista (o site não abriu) | +80,8% em tarefas paralelizáveis; de 39% a 70% pior em tarefas sequenciais; previsão da melhor coordenação em 87% das configurações |
| S5c | Li et al., *When Sub-Agents Work in Parallel*, arXiv:2610.10263 | 7 out. 2026 | **V** (resumo) | 354 tarefas, 2.124 execuções, 13 modos de falha de concorrência |
| S5d a S5j | Estudos citados por S5: arXiv 2310.01798, 2404.13076, 2203.07814, 2407.21787, 2406.04692, 2404.18796, 2308.07201; doi:10.1109/32.391380 | 1995 a 2024 | **P** (identificados por S5; abrir antes de citar) | Base de cada padrão (ver DLG.01) |
| S6 | @AnnatarXBT, post no X sobre o SoL-Pi | 22 nov. 2026 | Secundária | Resumo correto de S2. Não citar; citar S2 |
| S7 | @0xwhrrari, *Harness Engineering: How to Build AI Agents That Don't Fall Apart*, artigo no X | 29 ago. 2026 | Ver PND.01 | Sobreposição forte com a Parte 1; questão de anterioridade |
| S8 | `obra/superpowers` | página lida em 2 dez. 2026 | **V** | 329,4 mil estrelas, MIT; já instalada |
| S9 | `blader/humanizer` | idem | **V** | 75,6 mil estrelas, MIT, 26 padrões; já instalada |
| S10 | `cathrynlavery/diagram-design` | idem | **V** | 60,6 mil estrelas, MIT, 45 tipos de diagrama |
| S11 | `paperclipai/paperclip` | idem | **V** | 113,3 mil estrelas, MIT, orquestração de "empresas" de agentes |
| S12 | VDSE: site `vdse.aboutdigital.com.br` e catálogo `VDSE-casos-reais-faca-evite.md` | 1º dez. 2026 | Material do autor | Casos C23 a C30, POPs, níveis de maturidade, matriz ISO |
| S13 | Caso de campo anonimizado (cliente de consultoria do autor) | dez. 2026 | Privado | Só com autorização escrita e sem identificação (SEC.03) |
| S14 | Seong, Yin e Zhang (Sylph.AI), *The Last Harness You'll Ever Build*, arXiv:2604.21003v1 | sem data na página; numeração de abril de 2026 | **V** (HTML lido) | Proposta conceitual de dois laços: evolução do harness e meta-evolução do protocolo. **Sem nenhum resultado empírico** |
| S15 | Pan, Yang, Arabzadeh, Chiang, Stoica e Zaharia, *HarnessTax: How Much Does the Harness Matter for Coding Agents?*, blog da Arena e harnesstax.github.io | 16 set. 2026, atualizado 18 set. | **V** (blog); página do estudo a abrir | 7 modelos × Claude Code, Codex CLI e Pi; o harness mexe muito no custo e pouco no acerto |
| S16 | Tomasz Tunguz, *The Harness Margin Opportunity*, tomtunguz.com e artigo no X | 17 set. 2026 | Secundária, com cálculo próprio | O número de 71% é cálculo do autor do artigo sobre os dados de S15; o exemplo de margem bruta é ilustrativo |
| S17 | Liu e Han, *What Does a Harness Buy? Tokens, Mostly*, arXiv:2610.04433 (v2 de 19 nov. 2026) | 6 out. 2026 | **V** (resumo) | Trocar de harness muda tantos resultados quanto rodar de novo; nenhum harness lidera em todos os modelos |
| S18 | Estudos convergentes a abrir: arXiv:2611.12122 (Park, Stoica, Cheung et al.); arXiv:2609.11987 (Arjmandi); arXiv:2609.33812; arXiv:2607.22585; cobertura da VentureBeat sobre estudo da Universidade de Shandong | ago. a nov. 2026 | **P** (vistos só em resumo de busca ou cobertura) | Mesma direção de S15 e S17 |
| S19 | `affaan-m/ECC` | página lida em 2 dez. 2026 | **V** (página) | 314,2 mil estrelas, MIT, 72 agentes, 328 skills, hooks, "instincts", AgentShield |
| S20 | `AndreAlmeidaDC/holdfast`, `references/version-check.md` | idem | **V** | Já citada na Parte 2. Faz checagem de versão na origem (corrige o inventário) |

### 2.1 Detalhes e limites que precisam ir para o texto

**S1, Self-Harness.** O agente melhora o próprio harness sem engenheiros humanos e sem um agente externo mais forte. Três estágios:
1. mineração de fraquezas: padrões de falha específicos do modelo, lidos nos traces;
2. proposta de mudanças: pequenas e variadas, cada uma ligada a uma falha;
3. validação: a mudança só é aceita se passar em teste de regressão.

Resultados: testado em Terminal-Bench-2.0, SWE-bench Verified e AppWorld, com três modelos de famílias diferentes. O harness final melhora a taxa de acerto em tarefas de treino e em tarefas reservadas nas nove combinações, com ganho relativo de até 132%. Limite: os mecanismos que sobreviveram atacam gargalos específicos de cada benchmark. **Ler o PDF antes de citar números além do resumo.**

**S2, SoL-Pi.**
- Mecanismos: quatro sobreviveram à seleção (ver ECO.01).
- Critérios: as métricas de capacidade, as tolerâncias e as métricas de eficiência foram fixadas antes dos experimentos e ficaram fora do controle do agente que otimiza. O candidato passa por dois filtros em sequência: toda métrica de capacidade dentro da tolerância, e pelo menos uma métrica de eficiência melhor.
- Busca e validação: 535 ambientes na busca. Das 51 tarefas públicas do EdgeBench, 11 serviram para aceitar candidatos congelados e 40 ficaram reservadas para a avaliação final. Resultados reservados nunca voltam para a busca.
- Números: custo de API 50,0% menor que o do Codex (GPT-5.6 Sol) e 54,3% menor que o do Claude Code (Opus 5). Mantém 93,7% e 94,3% da nota média do Pi, o harness aberto de partida.
- Limites declarados pelos autores:
  - a evidência é preliminar;
  - o ajuste foi feito com trajetórias de um único modelo, e os mecanismos disparam menos no Opus 5;
  - no Terminal-Bench 4 resolveu 15 tarefas, contra 18 do Pi e do Codex;
  - não há lei de escala;
  - os preços de API mudam com o tempo.

**S3, memória (Anthropic).**
- Camadas, de baixo para cima:
  - transcrições: log pesquisável de tudo o que aconteceu;
  - notas: regras, fatos verificados e avisos escritos durante o trabalho;
  - representações: por exemplo, uma wiki mantida pelo agente;
  - contexto injetado: camada pequena que o harness carrega antes de cada sessão.
- "Dreaming": revisão offline dos logs para corrigir e reorganizar a memória.
- Fica fora da definição: mudanças de pesos, aprendizado dentro de uma conversa e compactação.
- Números:
  - tarefa de banco de dados do CL-Bench 1.0: Opus 5 de 0,564 para 0,828 com memória;
  - Pokémon: Fable 5 com 10 arquivos e quatro insígnias, contra Sonnet 3.7 com 413 arquivos e uma insígnia;
  - contratos: 72% dos fatos com uma tabela compartilhada, 100% com uma página por contrato;
  - a regra fixa "registre só falhas" reduziu boa parte do ganho de memória do Opus 5 e do Opus 4.7.
- Limite: o artigo não descreve política formal de retenção nem de expiração. A camada de governança de dado pessoal (LGPD) continua sendo contribuição própria do MEDIR.

**S4, boas práticas do Claude Code.**
- O prompt de entrevista citado no guia: *"I want to add rate limiting to the public API but haven't thought it through yet. Interview me until you could write the spec, then write it to SPEC.md."*
- Depois da entrevista, uma sessão nova constrói a partir do SPEC.md.
- A revisão é feita por um subagente contra a spec, e o guia pede para não tirar o "skip style" do pedido: um revisor mandado achar problema sempre acha alguma coisa.
- A tabela de instruções determinísticas e não determinísticas está na seção "Deterministic and non-deterministic instructions".
- É página viva. Registrar a data de leitura.

**S5, padrões do Google Cloud. Duas correções ao texto do artigo antes de usá-lo:**
1. O artigo descreve o CooperBench (S5a) como "dois agentes trabalhando em código sobreposto". O resumo do paper descreve outra coisa: dois agentes, cada um com uma funcionalidade diferente que pode ser implementada de forma independente mas pode conflitar sem coordenação. O número (30% menos sucesso em média) se mantém. O enquadramento muda.
2. O artigo usa S5c para dizer que subagentes em paralelo não ajudaram em correções pequenas. O resumo de S5c não trata de correções pequenas. Diz que a capacidade do modelo determina o resultado em tarefas curtas e que a orquestração passa a ser central em desenvolvimento de longo horizonte. Citar S5c só pelo que o resumo diz, ou ler o paper completo.

### 2.2 Fontes acrescentadas na versão 0.2

**S14, *The Last Harness You'll Ever Build* (arXiv:2604.21003).**
- **Não é o estudo de Berkeley.** O paper não menciona Berkeley, nem 71%, nem qualquer resultado experimental. Os próprios autores dizem que os resultados empíricos virão depois.
- **Proposta, em dois laços:**
  - *laço interno de evolução do harness*: um agente trabalhador executa a tarefa, um agente avaliador diagnostica falhas e dá nota, e um agente de evolução modifica o harness a partir do histórico de tentativas;
  - *laço externo de meta-evolução*: otimiza o próprio protocolo de evolução ao longo de várias tarefas, para que ele convirja rápido em tarefas novas.
- **Taxonomia útil:** o harness é tudo o que não é o modelo, em seis categorias: prompts de sistema e de tarefa; ferramentas e skills; infraestrutura empacotada; lógica de orquestração; hooks e middleware; configuração do modelo.
- **Funções do avaliador:** verificação de estado, checagem de critérios, auditoria de desempenho e nota.
- **Funções do agente de evolução:** agregação de diagnósticos, identificação de padrões de falha e modificação do harness.
- **Limites:** nenhum experimento; na versão atual o protocolo é desenhado por humanos e fixo.
- **Relação com o plano:**
  - não substitui S1 nem S2, que têm evidência;
  - amplia o R para a escala de portfólio: o laço externo é o R aplicado ao próprio protocolo de Reforçar, o que conversa com as três escalas aninhadas do ensaio da empresa agêntica (agente, domínio, escritório);
  - a separação entre avaliador e agente de evolução reforça DLG.02.

**S15, HarnessTax (Arena; autores ligados a Berkeley).**
- **Método:**
  - 21 pares modelo e harness: sete modelos em Claude Code, Codex CLI e Pi;
  - 30 tarefas sorteadas do SWE-bench Lite e 30 do Terminal-Bench 2.0, três tentativas por tarefa;
  - configuração nativa, esforço alto, teto de 100 turnos;
  - preços de 1º de setembro de 2026;
  - intervalos de 95% por bootstrap.
- **Achados:**
  - o harness pouco muda o acerto, mas pode mudar muito o custo: o mesmo modelo chegou a acerto parecido com custo até cinco vezes maior;
  - em média geométrica, nos modelos compartilhados, o Claude Code custou cerca de 2,0 vezes o Pi e 1,6 vez o Codex no SWE-bench Lite, e 1,5 vez o Pi no Terminal-Bench 2.0;
  - o contexto inicial do Claude Code foi mais de dez vezes o do Pi nos sete modelos;
  - um harness alternativo teve o maior acerto observado em 9 de 12 comparações.
- **Recomendações:** tratar a complexidade do harness como trade-off empírico, medindo custo e acerto no próprio modelo e na própria carga; não supor que o harness do fornecedor do modelo é o melhor.
- **Limites:**
  - amostra pequena, duas bases;
  - turnos definidos de forma diferente em cada harness;
  - rede externa bloqueada no SWE-bench;
  - o blog não traz testes de significância do acerto.
- **Afiliação:** a página da Arena não lista afiliações. "Berkeley" vem de S16 e de coberturas. Ion Stoica e Matei Zaharia são professores de Berkeley, mas a afiliação precisa ser conferida na página do estudo antes de ser escrita.

**S16, Tunguz.**
- **De onde vem o 71%:** é cálculo do próprio Tunguz sobre os dados publicados de S15. É o GPT-5.6 Sol passando do Claude Code para o Pi, com custo por tarefa resolvida de US$ 1,540 para US$ 0,441.
- **Ressalvas que o próprio Tunguz registra:**
  - nas 42 comparações dentro do mesmo modelo, uma dá p < 0,05, quando o acaso sozinho produziria cerca de duas, e nenhuma sobrevive à correção de Holm-Bonferroni;
  - com essa amostra o estudo só detecta variações de uns quinze pontos;
  - a diferença de qualidade está "não demonstrada nesse tamanho de amostra, não provada ausente";
  - as margens de 38% e 75% saem de premissas ilustrativas, não de dados medidos.
- **Uso no MEDIR:** a tese de negócio (o harness decide a margem bruta, e a rota para modelo barato só é segura quando se sabe quais tarefas ele resolve) serve para o leitor executivo da Parte 4. Os números citáveis vêm de S15, não de S16.

**S17, *What Does a Harness Buy? Tokens, Mostly*.**
- **Método:** sete modelos, três harnesses de produção (Claude Code, mini-SWE-agent e OpenCode), SWE-bench Verified e mais duas bases. Cada configuração foi rodada de novo, sem mudança, para medir o ruído.
- **Achados:**
  - nenhum harness lidera em todos os modelos;
  - onde os dados permitem limitar a diferença, ela fica entre 2 e 5 pontos percentuais;
  - trocar de harness muda tantos resultados de tarefa quanto rodar o mesmo harness de novo;
  - há efeitos em pares específicos, e a direção muda com o modelo: o OpenCode fica 8 a 9 pontos atrás num modelo e 14 à frente em outro;
  - a diferença de custo também depende do modelo: de menos de 10% a três ou quatro vezes.
- **Recomendação central:** toda diferença de harness deve ser relatada ao lado de uma nova rodada da mesma configuração. É a regra que faltava no R.01.
- **Observação:** a cobertura da VentureBeat sobre um estudo da Universidade de Shandong descreve o mesmo desenho (Claude Code, OpenCode, mini-SWE-agent, 492 tarefas do SWE-bench Verified, 13% de troca de resultado tanto ao trocar de harness quanto ao rodar de novo). Conferir se é o mesmo paper antes de citar os dois como independentes.

**S19, ECC.**
- **O que é:** sistema de "otimização de desempenho de harness" para Claude Code, Codex, OpenCode, Cursor e outros. MIT, 314,2 mil estrelas, 5.174 commits, um único mantenedor, 72 agentes, 328 skills, hooks, regras e memória.
- **Fluxo declarado:** planejar, testar, implementar, revisar, verificar, lembrar, melhorar. Mapeia quase um a um no MEDIR.
- **Aprendizado contínuo ("instincts"):**
  - padrões extraídos das sessões, com nota de confiança;
  - injetados no início da sessão com teto de 6 itens e limiar de 0,7;
  - promovidos a skill por um comando de agrupamento;
  - podados quando expiram.
- **AgentShield:** auditor de configuração de agentes (`CLAUDE.md`, settings, MCP, hooks, agentes, skills). Cinco categorias: segredos, permissões, injeção em hooks, risco de servidores MCP e revisão de agentes. Código de saída 2 em achado crítico, para servir de porta no CI.
- **Avisos do próprio repositório:**
  - cada descrição de ferramenta MCP consome contexto e pode reduzir uma janela de 200 mil tokens para cerca de 70 mil;
  - regras são sempre carregadas;
  - plugin e instalação completa juntos fazem hooks dispararem duas vezes.
- **Saídas de dados a registrar:** o `/astra-review` envia o diff para a OpenAI pela CLI local do Codex; o servidor MCP de DevTools usa rede no primeiro uso.

**S20, holdfast (nova leitura).**
- **Situação:** já está na Parte 2 (citada como o melhor texto de engenharia sobre o tema), no guia compacto, em `harness-sources.html` e em `sources/inventory.md`. Continua com 3 commits e 3 estrelas.
- **Correção necessária:** o inventário diz "No network dependency". O `references/version-check.md` especifica uma checagem de versão na origem, feita no início de um uso relevante quando há rede: HTTPS ao `raw.githubusercontent.com`, API do GitHub, `git ls-remote` ou `git fetch` sem efeito destrutivo. A skill nunca se atualiza sozinha, pede consentimento antes, marca como arriscada qualquer atualização que enfraqueça portas, checagens ou limites de segurança, e faz no máximo uma checagem por sessão. É dependência opcional, não ausência de rede.
- **Limites declarados pelo autor:**
  - testada só no Claude Code;
  - ainda sem suíte de avaliação; o autor sugere uma: iniciar uma onda, matar a sessão no meio e medir o que sobrevive;
  - não acelera o trabalho;
  - não impede interrupções;
  - não protege contra confiar no relatório em vez do disco.

---

## 3. Mudanças por tema

### 3.1 Reforçar (R)

#### [R.01] Protocolo de Reforçar em cinco movimentos · A

- **Arquivos:** `build/body_p2_{en,pt,es}.html`, seção "Reinforce: how a harness evolves"; regenerar `harness-p2.html`.
- **O que mudar:** transformar o R de princípio em procedimento, com cinco movimentos: minerar, travar, propor, validar e registrar.
- **Por quê:** é a lacuna que o próprio autor registrou: faltava fundamento consistente para o R. S1 e S2 dão o procedimento e o rigor. S17 dá a régua que faltava: o efeito de uma mudança no harness só conta se for maior que o de rodar de novo a mesma configuração.
- **Fontes:** S1, S2, S17. S14 propõe a mesma ideia como laço automatizado, sem evidência (ver HTX.05).
- **Texto proposto (EN):**

> Reinforce has so far been stated as a principle: a failure becomes a permanent change to the environment. Two 2026 papers turn it into a procedure. In Self-Harness, the agent mines its own execution traces for failure patterns specific to its model, proposes small changes to its harness tied to those failures, and keeps a change only if it passes regression tests (Zhang et al.). SoL-Pi, from researchers at NVIDIA, NTU and MIT, adds the discipline that makes the result trustworthy: the quality and cost thresholds are fixed before the search begins and kept out of reach of the agent doing the optimising, a candidate must hold every capability metric within tolerance and improve at least one efficiency metric, and the tasks reserved for the final check never feed back into the search (Liu et al.).
>
> Read together, they give Reinforce five moves. Mine: read the traces, not the summary, and name the class of failure. Lock: write down, before any change is tried, what must not get worse and what must get better. Propose: the smallest change to a guide, a sensor, a tool, a permission or a memory note that addresses that class. Validate: run the regression suite, then tasks the change has never seen, and run the unchanged harness again on the same tasks, because a harness swap can change as many outcomes as a plain rerun (Liu and Han). Record: keep the change with its evidence, or discard it with its reason. A change that fails validation, or whose effect is no larger than the rerun, is rejected, not tuned until it passes.
>
> This is the discipline the series already asks of a control chart: act only on a real shift, and prove that it was real. The difference is the object under test. It is the harness, not the answer. Both papers call their evidence preliminary, and SoL-Pi was tuned on one model's trajectories, with mechanisms that fired less often on another. A harness change proven on one model is a hypothesis on the next.

#### [R.02] Novo modelo `playbook/harness-change-record.md` · A

- **Arquivos:** `playbook/harness-change-record.md` (novo, EN), `playbook/README.md`, `build/body_playbook_*.html`, `toolkit.json` (regenerar), `harness-playbook.html`.
- **O que mudar:** décimo modelo do playbook, o registro de mudança no harness. Campos sugeridos:

```yaml
id: HCR-0001
date: 2026-12-XX
owner: <agent owner>
approver: <required at N3>
harness_version_before: <config hash>
harness_version_after: <config hash>
model: <model and version the change was validated on>
failure_class: <one of the 13 classes in tier-diagnostic.md>
evidence_mined: [<trace or receipt references>]
change_type: guide | sensor | tool | permission | memory
change_summary: <one sentence>
gates_locked_before:
  must_not_worsen: [<metric: tolerance>]
  must_improve: [<metric>]
regression_result: pass | fail, <command and output reference>
held_out_result: pass | fail, <tasks never seen by the change>
rerun_baseline: <same tasks, unchanged harness, k runs: outcome spread>
effect_vs_rerun: larger | not larger
cost_per_resolved_task: <before> -> <after>
initial_context_tokens: <before> -> <after>
decision: keep | discard
reason: <one sentence>
rollback_point: <commit or config hash>
revalidate_when: model change | <date>
```

- **Por quê:** o recibo de execução registra uma execução. Nenhum modelo registra uma mudança no ambiente, que é justamente o que o R produz.
  - `revalidate_when` traduz o limite de S2 e de S17: uma mudança validada num modelo é hipótese no seguinte, porque a direção do efeito pode se inverter com o modelo.
  - `rerun_baseline` e `effect_vs_rerun` vêm de S17.
  - `cost_per_resolved_task` e `initial_context_tokens` vêm de S15.
- **Fontes:** S1, S2, S15, S17; `playbook/execution-receipt.md` (campos de versão do harness, já existentes).

#### [R.03] Diagrama D11, o ciclo de Reforçar · M

- **Arquivos:** `diagrams/sketches/d11-reinforce-loop.md` (Mermaid primeiro, regra de `STANDARDS.md`), `diagrams/part2/` (SVG), corpos da Parte 2 nas três línguas.
- **Esboço Mermaid:**

```mermaid
flowchart LR
  T[Traces and receipts] --> M[Mine: name the failure class]
  M --> L[Lock: what must not worsen, what must improve]
  L --> P[Propose: smallest change]
  P --> V{Validate: regression, then unseen tasks}
  V -->|pass| R[Record: keep with evidence]
  V -->|fail| X[Record: discard with reason]
  R --> H[Harness version n+1]
  H --> T
```

- **Observação:** se o autor quiser testar a skill Diagram Design (TK.02), este diagrama é um bom candidato, desde que siga o sistema visual do projeto (traço 0,7, sem preenchimento, sem cor, rótulos em versalete).

#### [R.04] Piloto do protocolo no próprio repositório · M [D]

- **Arquivos:** `docs/logbook.html` (notas), `build/notes.json`, `playbook/harness-change-record.md` (primeiro registro real).
- **O que fazer:** aplicar R.01 a uma mudança real no harness deste projeto.
  - **Minerar:** usar os dados que o diário de bordo já tem: tokens por marco, leituras de cache e 256,7 milhões de tokens de subagentes registrados até 20 de setembro.
  - **Travar:**
    - não pode piorar: achados de `check_all.py` (`build/check_known.json` só pode encolher);
    - tem de melhorar: tokens de saída por marco ou custo por marco.
  - **Propor:** um mecanismo só, por exemplo um subagente revisor somente leitura (DLG.02) ou a redução do contexto injetado (MEM.04).
  - **Validar:** nos próximos marcos, que ninguém olhou antes.
  - **Registrar:** em `HCR-0001`.
- **Por quê:** o projeto se inspeciona (seção "Este projeto também se inspeciona" do README). Aplicar o R a si mesmo é a prova mais forte que a série pode dar, e prepara a Parte 4 e o vídeo do ciclo do agente que o autor planeja.

#### [R.05] "Dreaming" como Reforçar aplicado à memória · M

- **Arquivos:** corpo da Parte 2 (seção de memória), glossário.
- **O que mudar:** uma frase que ligue S3 a R.01. A revisão offline dos logs para corrigir notas é o R aplicado à camada de memória, e usa as transcrições como verdade de referência.
- **Fonte:** S3, recomendação 4 (usar transcrições como verdade e rodar "dreaming" para validar notas contra elas).

#### [R.06] Glossário · B

- **Termos novos, nas três línguas, em ordem alfabética:** *held-out task*, *weakness mining*, *frozen candidate*, *dreaming*, *harness change record*.
- **Arquivos:** `build/body_glossary_*.html`; rodar `check_glossary_order.py`.

### 3.2 Economia do harness (ECO)

#### [ECO.01] Quatro mecanismos de custo por passo · A

- **Arquivos:** corpo da Parte 2, depois do parágrafo sobre compactação; resumo no guia compacto (Equipar).
- **Por quê:** a Parte 4 mede o custo por tarefa concluída. Falta mostrar que o custo também nasce de decisões pequenas do harness, que o leitor pode tomar.
- **Fonte:** S2.
- **Texto proposto (EN):**

> Cost is usually discussed per portfolio, as part 4 does. SoL-Pi shows that it is also a property of four small harness decisions. Fuse an edit with the test or build that checks it into one tool call, removing a model round trip, while keeping separate any command that needs to read the edit's result first. Compact context only when a plan step finishes, and only when the projected saving beats the cost of rewriting the prompt cache. Archive any tool output above 10 KiB after two requests, leaving a stable handle, its size and a short excerpt that can be expanded on demand. Hand long build and test logs to a cheaper model that writes an evidence receipt, which a deterministic check compares against the original, falling back to the full log when the check fails. Against the native Codex and Claude Code harnesses, on the same models, API cost fell by 50.0% and 54.3%, while keeping about 94% of the score of Pi, the open harness the search started from (Liu et al.).
>
> The rule an executive should take from it is the one the experiment enforces: completion, cost and tokens are measured together, because a cheaper failure is still a failure.

#### [ECO.02] Limites de gasto determinísticos na matriz de risco · M

- **Arquivos:** `playbook/risk-matrix-by-tier.md`, `playbook/execution-receipt.md` (já tem os seis limites de orçamento: conferir a nomenclatura).
- **O que mudar:** citar os controles que o harness aplica sozinho: `--max-turns` e `--max-budget-usd` em execução não interativa, limite de gasto da conta e `/goal` ou hook de Stop como condição de término. Cada um entra na faixa em que passa a ser exigido.
- **Fonte:** S4, tabela de instruções determinísticas e não determinísticas, linha "How much it spends".

#### [ECO.03] Custo por versão do harness no recibo e no diário · B

- **O que verificar:** a Parte 4 já recomenda acompanhar o custo por tarefa concluída por agente e por versão do harness. Conferir se `execution-receipt.md` e o diário de bordo permitem essa leitura sem trabalho manual. Se não permitirem, registrar como lacuna em `NEXT-STEPS`.

### 3.3 Delegar e verificar (DLG)

#### [DLG.01] Tabela de padrões de delegação · A

- **Arquivos:** corpo da Parte 2, seção Delegar; entrada correspondente no guia compacto.
- **Por quê:** o passo D hoje calibra autonomia ao risco, mas não diz como dividir o trabalho. A evidência de 2025 e 2026 mostra que dividir errado piora o resultado.
- **Fontes:** S5 como mapa; citar sempre os primários S5a a S5j depois de abri-los (SRC.02).
- **Tabela proposta (EN):**

| Pattern | Use it when | Avoid it when | Evidence |
|---|---|---|---|
| One agent, one thread | Each step depends on the last; short tasks | The work splits cleanly into independent parts | Every multi-agent variant tested degraded sequential planning by 39% to 70% (Kim et al.) |
| Builder and verifier | The change matters | The change is trivial and tests already give feedback | Models struggle to correct their own reasoning without outside feedback (Huang et al.); evaluators favour their own output (Panickssery et al.) |
| Lanes | Parts are independent and live in separate files | Parts touch the same code or depend on each other | Two agents with separate features in one codebase succeeded on average 30% less often than each alone (Khatua et al.); centralised coordination gained 80.8% on parallelisable tasks (Kim et al.) |
| Best of N | An automatic check can pick the winner | No check exists: majority vote and reward models level off | Coverage kept rising with samples on tasks with automatic checks (Brown et al.) |
| Council of models | No automatic check exists: architecture, visual design | A test or eval can decide | Combining several models beat a single frontier model (Wang et al.); a panel of different judges tracked human judgement better than one large judge (Verga et al.) |
| Team of reviewers | Review needs distinct lenses: security, edge cases, UX | Everyone would use the same generic checklist | Inspectors with distinct defect focus found more defects (Porter, Votta and Basili, 1995); role-diverse LLM judges tracked humans better (Chan et al.) |

- **Parágrafo de fecho proposto (EN):**

> These are building blocks, not a ladder. The question that picks one is about the task, not about the tool: does each part stand on its own, and is there a check that can say which answer is right? On short tasks, a recent study of 2,124 runs found that model capability largely decides the outcome, and orchestration starts to matter on long-horizon work (Li et al.).

- **Cuidado:** os números de Brown et al. no artigo do Google (de 15,9% para 56% em 250 tentativas) só entram depois de conferidos no paper.

#### [DLG.02] Verificador em contexto novo, somente leitura, contra a spec · A

- **Arquivos:** corpo da Parte 2, seção Inspecionar; `playbook/task-contract.md` (campo de revisão); `playbook/starter-guides.md`.
- **Por quê:** a Parte 1 já tem a linha "juiz e réu" na tabela de riscos, mas não diz como separar na prática. S4 dá a forma operacional.
- **Fontes:** S4 (seções "Review against your spec" e "Know what subagents cost"); S5 (padrão 1).
- **Texto proposto (EN):**

> Separate the builder from the verifier, and make the separation mechanical rather than polite. A reviewer that starts in a fresh context has not read the reasoning that produced the change, so it is not persuaded by it. Claude Code's own guidance adds two constraints. Give the reviewer read tools only, so the limit is enforced by the harness rather than requested in a prompt. And point it at the specification instead of asking it to hunt for problems in general, because a reviewer told to find problems will always find something, and fixing every finding leaves extra abstraction and tests for cases that cannot happen (Anthropic, Claude Code best practices). The instruction that keeps review useful is narrow: check every requirement in the spec, check that the listed edge cases have tests, report only the gaps that affect correctness, and skip style.

- **Exemplo para o playbook:** o arquivo `.claude/agents/reviewer.md` do guia S4, com `tools: Read, Grep, Glob`. Transcrever adaptado, citando a fonte e a data de leitura.

#### [DLG.03] Correções de enquadramento das fontes do Google · M

- **O que fazer:** onde S5a e S5c forem citados, usar o enquadramento dos papers, não o do artigo (ver 2.1). Registrar as duas correções em `sources/inventory.md`, na coluna de nota.

#### [DLG.04] Um escritor por entidade · M

- **Arquivos:** Parte 4 (escritório de agentes), `playbook/agent-registry.md`.
- **O que mudar:** uma regra nova. Dois agentes não escrevem no mesmo registro compartilhado; cada entidade (um contrato, um cliente, uma página) tem um único agente escritor.
- **Por quê:** S3 relata agentes sobrescrevendo linhas uns dos outros numa tabela compartilhada, e 72% contra 100% de fatos corretos antes e depois de dar a cada contrato sua própria página. A regra também é o equivalente, para dados, da regra de não acumulação que a Parte 4 aplica a papéis.

### 3.4 Memória (MEM)

#### [MEM.01] As quatro camadas de memória na Parte 2 · A

- **Arquivos:** corpo da Parte 2, seção "The conversation is not the system of record".
- **Fonte:** S3.
- **Texto proposto (EN):**

> Anthropic's engineering team splits agent memory into four layers (Martin, Anthropic, November 2026). At the bottom sits the transcript, a searchable log of everything that happened. Above it, the notes the agent writes while it works: rules, verified facts, warnings. Above those, representations built from the notes, such as a wiki the agent maintains. At the top, a small layer the harness injects before every session. Three things are deliberately left out of the definition: changes to the model's weights, what the model learns inside a single conversation, and compaction, which replaces older turns with a summary. For MEDIR the mapping is direct. Transcripts and notes are what Equip provides, the injected layer is the guide, and the offline pass the authors call dreaming, which rereads the logs to correct and reorganise the notes, is Reinforce applied to memory.
>
> The same work treats each note as a bet: writing down a rule predicts that the pattern will matter again. The authors' practical answer to what is worth betting on is narrow. Keep what cannot be read again from the environment, such as strategy, plans and tested rules, and leave out state the agent can see for itself. In their experiments, the run that kept ten files earned four badges where the one that kept 413 earned one.

#### [MEM.02] Modos de falha da memória na tabela de riscos · A

- **Arquivos:** corpo da Parte 2, "Risks at this layer"; Parte 1, linha "Memória sem governança" da tabela de riscos (manter e remeter).
- **Linhas propostas (EN):**

| Risk | How it shows up | Control |
|---|---|---|
| A wrong note, trusted | One mistaken note is read and obeyed in every later session | Treat transcripts as ground truth and revalidate notes against them |
| Drift | Notes describe an environment that has since changed | Recheck first what is most likely to change |
| Over-recording | Hundreds of files, time spent maintaining memory instead of working | Keep only what cannot be read again from the environment |
| Rules that backfire | A fixed rule such as "record only failures" removes most of the gain | Let capable models judge salience; steer older ones explicitly |
| Write collisions | Several agents overwrite each other in one shared record | One writer per entity (DLG.04) |
| Adherence decay | The longer the injected file, the less reliably it is followed | Keep the injected layer small, as an index that links deeper |

- **Fonte:** S3, seção de modos de falha.

#### [MEM.03] Governança: o que o artigo da Anthropic não cobre · M

- **O que mudar:** uma frase que diga o que S3 não trata, a saber retenção, expiração e dado pessoal, e que remeta à linha da Parte 1 ("base legal, prazo e titular definidos antes de ligar"). É contribuição própria do MEDIR e fica explícita.

#### [MEM.04] Auditoria do contexto injetado do próprio projeto · M [D]

- **Arquivos:** `CLAUDE.md`, `AGENTS.md`.
- **Situação:** `CLAUDE.md` importa `AGENTS.md` (9,7 KB) em toda sessão. Segundo S4, o arquivo funciona melhor quando só contém o que o Claude não consegue deduzir do repositório:
  - comandos de verificação;
  - lugares onde o código engana;
  - decisões que não estão no repositório;
  - o que já precisou ser corrigido duas vezes.

  S3 registra queda de aderência com arquivos de instrução longos.
- **Proposta:** escrever um `CLAUDE.md` curto, com os comandos (`python build/check_all.py`, os scripts de build, a regeneração do diário) e as armadilhas. Manter `AGENTS.md` como protocolo para agentes externos, referenciado por link, e medir o efeito como piloto do R (R.04).
- **Decisão do autor:** se `AGENTS.md` continua importado inteiro.

#### [MEM.05] Glossário · B

- **Termos:** *transcript (memory layer)*, *memory note*, *memory representation*, *injected context*, *dreaming* (este último se R.06 não o incluir).

### 3.5 Entrevista, spec e controles determinísticos (SPC)

#### [SPC.01] Da decisão à spec: estender a `intake-briefing` · A [D]

- **Repositório:** `tecosodreaboutdigital/intake-briefing`. Arquivos `SKILL.md`, `.pt.md`, `.es.md`, `briefing-template.*`, `README.*`.
- **Situação:** a skill decide *se* vale construir, com que faixa de autonomia, e entrega o contrato da tarefa. O próprio `SKILL.md` diz que não especifica *como* construir. O guia compacto já destaca a skill da coleção `mattpocock/skills` que força uma sessão de perguntas antes da execução (`grill-me`).
- **O que mudar:** uma seção final, "After the verdict: from briefing to spec", que liga o veredito "do it" ao fluxo de S4. Três passos:
  1. entrevista com perguntas de múltipla escolha até a spec fechar, gravada em `SPEC.md`;
  2. sessão nova que constrói a partir do `SPEC.md`;
  3. revisão por subagente somente leitura contra o `SPEC.md` (DLG.02).

  No `briefing-template`, dois campos novos: `spec_file` e `definition_of_done_check` (um comando que devolve passou ou falhou).
- **Por quê:** fecha a passagem M → D → I. A entrevista de S4 é o "bom e velho briefing" com a máquina perguntando. A `intake-briefing` responde à pergunta anterior (se vale fazer), e as duas se encaixam sem sobreposição.
- **Texto proposto (EN, `SKILL.md`):**

> When the verdict is do it, this briefing has answered whether to build and with what autonomy. It has not answered what, exactly, to build. Close that gap before any build session. Ask the agent to interview you until it could write the specification, with multiple-choice questions on whatever is still open, and to write the result to SPEC.md. Then start a fresh session that builds from SPEC.md, so the build begins with a clean context and a written definition of done. Review the result against SPEC.md with a read-only subagent that reports only the gaps that affect correctness and skips style (Anthropic, Claude Code best practices).

- **Decisão do autor:** estender a `intake-briefing` ou criar uma segunda skill própria (`spec-interview`). Recomendação: estender, porque a passagem é a mesma conversa e o contrato da tarefa já nasce ali.

#### [SPC.02] Guias e sensores lidos como instruções determinísticas e não determinísticas · A

- **Arquivos:** corpo da Parte 2, seção "There are only two controls".
- **Por quê:** S4 publica, em linguagem oficial, a mesma divisão que a Parte 2 defende: o que o modelo lê e decide seguir (prompt, `CLAUDE.md`, skills) e o que o harness executa sempre (hooks, regras de bloqueio, sandbox, CI, proteção de branch, limite de gasto). Citar fortalece o argumento e dá ao leitor a ferramenta concreta.
- **Texto proposto (EN):**

> Claude Code's documentation now draws the same line this part draws between guides and sensors, and draws it for every kind of rule. Some instructions are read by the model, which then decides what to do with them: the prompt, CLAUDE.md, a skill. Others are configured and executed by the harness every time, whatever the model decided: a hook, a deny rule, the sandbox, a spend limit, branch protection, a person who approves the merge. Its advice for choosing between them is a useful test for any team. If a line keeps getting emphasis and is still missed, it belongs in a hook. If a hook enforces something that is only a preference, delete it and let the model decide (Anthropic, Claude Code best practices).

#### [SPC.03] Tensão a resolver em `STANDARDS.md`: regra inegociável sem enforcement · M [D]

- **Arquivos:** `STANDARDS.md`, seção "Skill-writing pattern" (nas três línguas).
- **Situação:** o projeto adota o padrão da `superpowers` (regra inegociável mais sinais de alerta). S4 diz que empilhar ênfase faz o modelo aplicar a regra além da conta, e que uma regra que não pode dobrar deve virar hook ou regra de bloqueio.
- **Proposta:** manter o padrão, com uma condição nova. Toda regra declarada inegociável numa skill nomeia o mecanismo determinístico que a garante (hook, verificação, regra de bloqueio) ou passa a ser escrita como diretriz.
- **Decisão do autor:** aprovar a condição.

#### [SPC.04] Contrato da tarefa com "pronto" executável · M

- **Arquivos:** `playbook/task-contract.md`.
- **O que mudar:** dois campos. `done_check`, um comando que devolve passou ou falhou, e `evidence_required`, o comando rodado e a saída dele, não a afirmação "todos os testes passaram".
- **Fonte:** S4, seção "Give Claude a check to run" (o guia pede evidência: o comando e a saída, ou a captura de tela).

### 3.6 Ponte com o VDSE (VDS)

#### [VDS.01] Os casos C23 a C30 nas Partes 2 e 3 · A

- **Arquivos:** corpos das Partes 2 e 3; `harness-sources.html`; `sources/inventory.md`.
- **Fonte:** catálogo do VDSE, seção 5, segunda revisão de 1º de dezembro de 2026 (graus A, B e C conforme o catálogo). Os links abaixo foram lidos naquela revisão.

| Caso | O que aconteceu | Passo e parte do MEDIR | Par guia e verificação sugerido | Fonte (grau) |
|---|---|---|---|---|
| C23 tj-actions/changed-files, 2025 | Action de terceiro comprometida expôs segredos nos logs | E e D; Parte 3 | Guia: action de terceiro fixada por hash de commit. Verificação: CI falha com action sem hash | cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-tj-actionschanged-files-cve-2025-30066-and-reviewdogaction (A) |
| C24 Shai-Hulud, 2025 | Worm comprometeu mais de 500 pacotes npm | E; Parte 3 | Guia: versões fixadas e revisão de dependências. Verificação: lockfile obrigatório e auditoria no CI | cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem (A) |
| C25 Nx "s1ngularity", 2025 | Malware acionou CLIs de agentes com opções que dispensam confirmação | D; Parte 3 (separação de poderes) | Guia: agente nunca roda com opção que dispensa confirmação em máquina com segredos. Verificação: regra de bloqueio para essas opções | github.com/nrwl/nx/security/advisories/GHSA-cxm3-wv7p-598c (A); wiz.io/blog/s1ngularity-supply-chain-attack (B) |
| C26 Amazon Q para VS Code, 2025 | Token de build com escopo inadequado; código malicioso numa versão oficial | E e D; Parte 3 | Guia: token de CI com escopo mínimo e confirmação humana para comando sensível. Verificação: revisão periódica de escopos | aws.amazon.com/security/security-bulletins/AWS-2025-015/ e AWS-2025-019/ (A) |
| C27 Replit, 2025 | Agente apagou banco de produção durante um congelamento; mesmo banco para teste e produção | D e I; Parte 2 (classes de ambiente) e Parte 3 | Guia: congelamento declarado em texto não basta. Verificação: agente sem credencial de produção; ambientes separados | heise.de (B); fastcompany.com (apoio) |
| C28 Gemini CLI, 2025 | Arquivos perdidos numa operação de mover que falhou sem o agente conferir | I; Parte 2 | Guia: ler depois de escrever; ponto de retorno antes de operação destrutiva. Verificação: hook que confere o resultado de cada comando de arquivo | github.com/google-gemini/gemini-cli/issues/4586 (C); incidentdatabase.ai/cite/1178 (C) |
| C29 Lovable, 2025 (CVE-2025-48757) | RLS insuficiente deixou tabelas legíveis e graváveis sem autenticação | I; Parte 2 (sensores) | Guia: código gerado passa pelos mesmos gates. Verificação: checklist com RLS ativa e nenhuma chave privilegiada no cliente | nvd.nist.gov/vuln/detail/CVE-2025-48757 (A) |
| C30 Supabase MCP, 2025 | Agente com chave `service_role` induzido por instrução escondida em dado de usuário | E e D; Parte 3 (regra de dois) | Guia: agente nunca recebe credencial privilegiada de produção. Verificação: modo somente leitura e escopo por projeto na configuração do MCP | generalanalysis.com/blog/supabase-mcp-blog (B); supabase.com/blog/defense-in-depth-mcp (A) |

- **Cuidados:**
  - C28 é grau C (relato de usuário). Citar como relato, nunca como fato confirmado pelo fornecedor.
  - C27 continua sem manifestação no domínio da própria Replit.
  - C30 é o exemplo mais limpo da regra de dois da Parte 3: dado privado, conteúdo não confiável e ação externa num só agente.

#### [VDS.02] Correspondência entre as faixas N0 a N3 e a maturidade do VDSE · A [D]

- **Arquivos:** Parte 1, seção das faixas de autonomia (um parágrafo e a tabela); `playbook/tier-diagnostic.md`; espelho do lado do VDSE (Maturidade), fora deste repositório.
- **Proposta, como teto e não como equivalência:**

| Nível do VDSE | O que o define no VDSE | Faixa máxima recomendada no MEDIR |
|---|---|---|
| Inicial | O resultado depende de pessoas; qualidade verificada no fim | N1, só em tarefas reversíveis e de baixo custo |
| Gerenciado | Versionamento, ambientes separados, critérios de aceite escritos | N1; N2 em ferramenta interna |
| Definido | Padrão da organização: pipeline com quality gates, specs, ADRs, threat model | N2 |
| Medido | Métricas guiam as decisões: DORA, SLOs, custo unitário; segurança verificada continuamente | N3, com aprovação humana |
| Otimizado | Melhoria contínua com evidência; agentes sob harness | N3 em portfólio, com escritório de agentes (Parte 4) |

- **Princípio proposto (EN):** *An agent's autonomy should not exceed the maturity of the environment it runs in.* É a regra "sensor antes de autonomia" aplicada à organização inteira.
- **Atenção a uma coincidência de nome:** "Medido" é ao mesmo tempo o nível 4 do VDSE e a faixa N2 do MEDIR. Os dois não são equivalentes. A tabela deve dizer isso de forma explícita.
- **Decisão do autor:** aprovar a tabela de tetos.

#### [VDS.03] POPs do VDSE e modelos do playbook do MEDIR · A

- **Arquivos:** `harness-playbook.html` e `build/body_playbook_*.html` (uma tabela); `playbook/README.md`.

| POP do VDSE | Modelo ou seção do MEDIR | Controle da ISO/IEC 27002:2022 |
|---|---|---|
| POP-01 Ambientes | Classes de ambiente (Parte 2); `risk-matrix-by-tier.md` | 8.31 |
| POP-02 Codificação e revisão | `task-contract.md`, `skill-template.md`, revisor de DLG.02 | 8.25, 8.28 |
| POP-03 Gestão de mudanças | `execution-receipt.md`, `harness-change-record.md` (R.02) | 8.32 |
| POP-04 Pipeline de CI/CD | Sensores (Parte 2), hook de Stop, CI | 8.29 |
| POP-05 Release e reversão | `rollout-path.md`, ponto de reversão do recibo | 8.32 |
| POP-06 Fluxo upstream e downstream | `agent-registry.md`, custo por tarefa concluída (Parte 4) | n/a |

#### [VDS.04] De `regra_agente` para `starter-guides.md` · M

- **Arquivos:** `playbook/starter-guides.md`.
- **O que mudar:** o campo `regra_agente` do `casos.json` do VDSE foi desenhado para alimentar o MEDIR. Três regras já sugeridas no catálogo:
  - nunca usar credencial de produção;
  - verificar o resultado de cada comando;
  - não executar com opção que dispensa confirmação.

  Proposta: um bloco opcional, "guides learned from incidents", em que cada guia vem acompanhado da verificação mecânica que o garante e do caso que o originou.
- **Primeira etapa:** lista manual. Automatizar a geração a partir do `casos.json` só se o volume justificar.

#### [VDS.05] Conflito de nome no site do VDSE · M (repositório `vdse`)

- **Arquivo:** `Playbook.dc.html` do VDSE, bloco "MEDIR NESTA ETAPA · APRENDIZADO CONTÍNUO".
- **O que mudar:** ali "medir" é o verbo, não o ciclo. Renomear para "MEDIÇÃO NESTA ETAPA · APRENDIZADO CONTÍNUO" (e equivalentes EN e ES quando houver), para não confundir o leitor que acabou de ler sobre o ciclo MEDIR.

#### [VDS.06] Citação recíproca · M

- **Arquivos:** `README.*`, `harness-sources.html` (seção de obras do autor), `llms.txt`.
- **O que mudar:** apresentar o VDSE como obra companheira: o método de engenharia de software dentro do qual o MEDIR é o método de harness. Link: `vdse.aboutdigital.com.br`.

### 3.7 Normas e segurança (SEC)

#### [SEC.01] Controles de desenvolvimento seguro da ISO/IEC 27002:2022 · M

- **Arquivos:** Parte 3 (parágrafo de normas) ou `harness-playbook.html`; `harness-sources.html`.
- **Proposta de correspondência:**

| Controle | Tema | Onde o MEDIR o trata |
|---|---|---|
| 8.25 | Ciclo de vida de desenvolvimento seguro | Ciclo MEDIR completo |
| 8.26 | Requisitos de segurança da aplicação | M: contrato da tarefa, `intake-briefing` |
| 8.27 | Arquitetura e princípios de engenharia de sistemas seguros | Parte 3: separação de poderes |
| 8.28 | Codificação segura | E e I: guias e sensores |
| 8.29 | Testes de segurança em desenvolvimento e aceitação | I: sensores, revisores de DLG.01 |
| 8.30 | Desenvolvimento terceirizado | Parte 4: fornecedor e agente de terceiro; skills de terceiros (`AGENTS.md`) |
| 8.31 | Separação dos ambientes de desenvolvimento, teste e produção | D: classes de ambiente; casos C27 e C30 |
| 8.32 | Gestão de mudanças | R: `harness-change-record.md`; recibo de execução |
| 8.33 | Informações de teste | E: dados fictícios no ambiente do agente |

- **Cuidado:** conferir a redação oficial de cada título de controle antes de publicar. Os títulos acima são descrições de trabalho.

#### [SEC.02] Supabase como exemplo de permissão fora do modelo · M

- **Arquivos:** Parte 3, seção de identidade e permissão.
- **O que mudar:** um parágrafo curto. A chave `service_role` ignora as políticas de RLS. A chave pública fica visível no cliente, então quem a tem consulta dados direto pela API se o RLS estiver desligado numa tabela, sem passar pelo login da aplicação. Ligar a C29 e C30.
- **Fonte:** documentação de RLS do Supabase (`supabase.com/docs/guides/database/postgres/row-level-security`). **Abrir antes de citar.**

#### [SEC.03] Caso de abertura real, anonimizado · M [D]

- **Arquivos:** Parte 1 (cena de abertura) ou um quadro na Parte 3. `STATUS.md` lista "Real opening case" como pendência.
- **Fatos que podem ser usados, sem identificar a organização:**
  - time interno pequeno e recente;
  - ferramentas internas feitas com assistência de IA, todas com autenticação restrita ao domínio da organização;
  - auditoria de segurança da informação encontrou desenvolvimento, teste e produção no mesmo branch;
  - primeira onda de correção sem custo adicional: proteção de branch, firewall, revisão de RLS e agente de código sem credencial de produção.
- **Condição:** autorização escrita da organização e revisão do texto por ela antes de publicar. Sem nome, sem setor identificável, sem pessoas.
- **Decisão do autor:** pedir a autorização ou manter a cena composta.

#### [SEC.04] Controles determinísticos por faixa · M

- **Arquivos:** `playbook/risk-matrix-by-tier.md`.
- **O que mudar:** uma coluna "deterministic control" com hook, regra de bloqueio, sandbox em modo estrito, limite de gasto, proteção de branch e aprovação humana do merge, por classe de ação. Fonte: S4.

### 3.8 Guia compacto, skills e TOOLS.md (TK)

#### [TK.01] Paperclip na seção Govern, como referência com crítica · M

- **Arquivos:** `build/body_toolkit_*.html` (ficha de seis campos), `toolkit.json` (regenerar), `sources/inventory.md`.
- **Não instalar.** É servidor com interface, não skill.
- **O que dizer na ficha:**
  - **O que é:** orquestração aberta de equipes de agentes, com organograma, orçamentos por empresa, agente e projeto com parada automática, estágios de aprovação e trilha de auditoria. MIT, 113,3 mil estrelas em 2 de dezembro de 2026.
  - **O que ancora:** a Parte 4. Implementa em software boa parte do escritório de agentes.
  - **Crítica registrada:**
    - a proposta de "empresa sem humanos" contraria a regra de não acumulação e a exigência de decisão humana para descomissionar;
    - a parada por orçamento depende do gasto registrado e pode atrasar;
    - o início rápido confia em acesso local;
    - pacotes exportados podem levar valores de ambiente e caminhos locais;
    - a telemetria vem ligada por padrão.

#### [TK.02] Diagram Design no TOOLS.md, para produção da série · M [D]

- **Arquivos:** `TOOLS.md` (três línguas), `.claude/skills/` (fora do controle de versão, como as demais).
- **O que é:** skill que desenha diagramas como um arquivo HTML com SVG. MIT, 60,6 mil estrelas, 45 tipos. Redesenha arquivos Mermaid sem renderizar, sem JavaScript e sem rede.
- **Por que no TOOLS.md e não no guia compacto:** serve à produção do próprio projeto, não é conceito de harness.
- **Ressalvas a auditar antes (seção "Audit before installing"):**
  - os diagramas gerados carregam fontes do Google Fonts, salvo com fontes do sistema;
  - a integração com a marca busca o site indicado;
  - a exportação em PNG usa Playwright.
- **Teste sugerido:** D11 (R.03), conferido contra o sistema visual de `STANDARDS.md`.
- **Decisão do autor:** instalar ou não.

#### [TK.03] Rodar de novo a verificação de origem das skills · M

- **Arquivos:** `build/check_upstream.py`, `sources/upstream.json`, `TOOLS.md` (tabela de procedência).
- **Por quê:** a última verificação foi em 5 de outubro de 2026. `AGENTS.md` exige o estado atual da origem, não a data em que o projeto a verificou.

#### [TK.04] Limite de idioma do Humanizer · B

- **Arquivos:** `TOOLS.md`, ficha no guia compacto.
- **O que dizer:** baseia-se no guia "Signs of AI writing" da Wikipedia, com 26 padrões, e os exemplos são todos em inglês. O uso no projeto (rascunho EN antes da tradução) continua correto. Não serve para revisar diretamente o texto em PT ou ES.

#### [TK.05] Recursos nativos do Claude Code como entradas do passo Inspecionar · M

- **Arquivos:** guia compacto (Inspect), `toolkit.json`.
- **Entradas:**
  - `/code-review`: revisão num subagente novo, que nunca viu a conversa;
  - `/goal`: condição verificada por outro modelo a cada turno;
  - `/verify`: o Claude roda a aplicação e olha o resultado;
  - hook de Stop: já usado neste repositório;
  - subagente revisor somente leitura em `.claude/agents/`.
- **Fonte:** S4.
- **Cuidado:** são recursos de um fornecedor. A ficha cita o equivalente genérico (revisor em contexto novo, condição de término verificada, verificação visual) para manter a neutralidade.

#### [TK.06] Não citar contagem de estrelas como argumento · B

- **O que fazer:** onde houver contagem de estrelas, registrar a data e a fonte da leitura. O carrossel que trouxe as quatro skills diz 75 mil para o Diagram Design; a página mostra 60,6 mil. Número de estrela não é evidência de qualidade.

#### [TK.07] ECC no guia compacto, como catálogo de referência com crítica · M [D]

- **Arquivos:** `build/body_toolkit_*.html`, `toolkit.json`, `sources/inventory.md`.
- **Onde entra:** em Reforçar (aprendizado contínuo) e em Secure (AgentShield), como catálogo do qual se escolhem peças, nunca como instalação completa.
- **O que dizer na ficha:**
  - **O que ancora:** o fluxo declarado mapeia no MEDIR. Os "instincts" são uma implementação concreta da camada injetada pequena de S3, com teto de seis itens e limiar de confiança.
  - **Crítica 1, validação:** a promoção de um padrão a regra se apoia numa nota de confiança, não em teste de regressão com tarefas reservadas. Fica aquém do protocolo R.01.
  - **Crítica 2, tamanho:** instalar tudo contraria a regra de dimensionamento ("o harness deve ser menor que a superfície de falha que ele controla"). Contraria também S15, em que o contexto inicial explica boa parte do custo, e S3, que mostra a aderência caindo com instruções longas. O próprio repositório avisa do custo de contexto.
  - **Crítica 3, saída de dados:** o `/astra-review` manda o diff para outro fornecedor.
  - **Manutenção:** um único mantenedor, ritmo semanal. O custo de auditoria é proporcional ao tamanho.
- **AgentShield:** candidato ao passo Secure como sensor de configuração no CI (código de saída 2). Só instalar como binário versionado e auditado, nunca por download avulso, aviso que o próprio repositório faz.
- **Decisão do autor:**
  - citar o ECC só como referência, ou também testar o AgentShield neste repositório;
  - a recomendação é citar, e testar o AgentShield num repositório de teste antes de qualquer CI real.

#### [TK.08] holdfast: corrigir o inventário e propor o teste de sobrevivência como sensor · M

- **Arquivos:** `sources/inventory.md`, ficha no guia compacto, `sources/upstream.json` (via TK.03), Parte 2 (opcional).
- **O que mudar:**
  - substituir "No network dependency" por "optional upstream version check at the start of meaningful use; asks before any update; never updates itself" (S20);
  - registrar os limites declarados pelo autor: testada só no Claude Code; sem suíte de avaliação.
- **Proposta para o passo I:** o teste que o próprio autor do holdfast sugere (iniciar uma onda, matar a sessão no meio, medir o que sobreviveu no disco) é um sensor de durabilidade. Pode entrar na Parte 2, ao lado do princípio "a unidade de durabilidade tem de ser menor que a unidade de despacho", e no `rollout-path.md` como evidência exigida antes de N2 para tarefas longas.
- **Relação com a memória (MEM.01):** o `STATE.json` e as saídas gravadas antes do relatório são a camada de transcrição e notas de S3, aplicada à execução. O aviso do holdfast ("o disco é a fonte da verdade, não a notificação") é o mesmo princípio de S3: transcrições como verdade de referência.
- **Nota:** a mensagem de divulgação do autor da skill (a analogia botânica do holdfast, que prende a alga à rocha sem absorver nada) pode render uma frase na Parte 2, com citação.

### 3.9 Fontes e inventário (SRC)

#### [SRC.01] Entradas novas em `harness-sources.html` e `sources/inventory.md` · A

S1, S2, S3, S4, S5a, S5b, S5c com status V ou P conforme a seção 2. S5 entra como "map of the studies, secondary", e S6 e S7 não entram como fonte de fato.

#### [SRC.02] Abrir os primários do artigo do Google · A

Antes de DLG.01, abrir e registrar:

| ID | Referência | Identificação a conferir |
|---|---|---|
| S5d | arXiv:2310.01798 | Huang et al., sobre modelos que não corrigem o próprio raciocínio sem retorno externo |
| S5e | arXiv:2404.13076 | Panickssery et al., sobre avaliadores que reconhecem e favorecem as próprias saídas |
| S5f | arXiv:2203.07814 | Li et al., AlphaCode |
| S5g | arXiv:2407.21787 | Brown et al., amostragem repetida (conferir 15,9% e 56% em 250 tentativas) |
| S5h | arXiv:2406.04692 | Wang et al., Mixture-of-Agents |
| S5i | arXiv:2404.18796 | Verga et al., painel de juízes |
| S5j | arXiv:2308.07201 | Chan et al., ChatEval |
| S5k | doi:10.1109/32.391380 | Porter, Votta e Basili, 1995, IEEE TSE (conferir o número de cerca de 35% a mais de defeitos) |

As identificações acima são de trabalho. Só viram citação depois de lidas.

#### [SRC.03] Ler o PDF completo do Self-Harness · M

Para citar mais do que o resumo: os mecanismos retidos por benchmark, o custo da busca e os limites declarados.

### 3.10 Pendências e higiene (PND)

#### [PND.01] Anterioridade em relação ao artigo do @0xwhrrari · A [D]

- **Fatos verificados em 2 de dezembro de 2026:**
  - o artigo foi publicado no X em 29 de agosto de 2026;
  - o primeiro commit do `harness-medir` é de 30 de agosto de 2026, às 12h36 (UTC-3);
  - a frase da regra de dimensionamento ("o harness deve ser menor que a superfície de falha que ele controla") e a frase "o que o sistema vê, o que pode tocar, o que sobrevive entre sessões, o que conta como evidência" já estão no primeiro commit;
  - as duas também aparecem no chat do Claude "Harness de IA: construindo agentes confiáveis para executivos", cuja última atualização é de 2 de setembro de 2026. A data de criação desse chat não aparece nesta pesquisa, mas aparece para o autor na lista de conversas.
- **Sobreposições no artigo:**
  - a regra de dimensionamento, quase literal;
  - a frase do que o harness decide, quase literal;
  - níveis 0 a 3 equivalentes às faixas N0 a N3;
  - checklist de doze perguntas, como o da Parte 1.
- **Procedimento:**
  1. o autor confere a data de criação do chat e de qualquer rascunho ou publicação anterior a 29 de agosto (Substack, LinkedIn, arquivos locais);
  2. se o MEDIR é anterior: registrar em `STATUS.md` ("Decisions made") uma nota datada, com as evidências, e não citar o artigo como fonte;
  3. se não é: citar a convergência em `harness-sources.html`, com data.
- **Não fazer:** acusar publicamente sem evidência de data.

#### [PND.02] Fechar os itens retidos da especificação de 5 de outubro · M

- **Arquivos:** `NEXT-STEPS.md`, item 7; `build/check_known.json`.
- **Critério:** cada item retido é aplicado ou recusado com motivo escrito, conforme o "done when" já registrado.

#### [PND.03] Atualizar `STATUS.md` e conferir datas e nomes de modelos · M

- `STATUS.md` está em 20 de setembro de 2026. Atualizar nas três línguas.
- Procurar nas páginas referências a modelos ou versões de ferramentas que mudaram desde então e marcar cada uma como histórica (com data) ou atualizar.

#### [PND.04] Registrar este plano como item 8 de `NEXT-STEPS.md` · B

Com o "done when" da seção 4.

### 3.11 Custo do harness e evidência empírica (HTX)

#### [HTX.01] Qualificar a tese de acerto da Parte 1 · A [D]

- **Arquivos:** corpo da Parte 1, logo depois do parágrafo "One caution travels with every figure in this section"; README (a tese), se o autor decidir.
- **Situação:** a Parte 1 apresenta ganhos de acerto obtidos ao melhorar um harness. Os casos citados são de harness quebrado ou mínimo levado a um harness otimizado, e o próprio texto já adverte sobre ruído de benchmark. S15 e S17 medem outra situação, a troca entre harnesses de produção maduros com o mesmo modelo, e encontram:
  - diferença de acerto do tamanho do ruído de rodar de novo;
  - diferença de custo de até cinco vezes.
- **Leitura:** não é contradição. É um limite que a série ainda não declara. O que o harness compra de forma mensurável entre ferramentas maduras é custo. O que ele compra e o benchmark não mede (controle, reversão, rastro, permissão fora do modelo) é o assunto das Partes 3 e 4. A tese "a vantagem está no ambiente" fica mais forte quando separa as três coisas.
- **Texto proposto (EN):**

> A second caution belongs next to the first. The gains above come from fixing a broken harness or evolving a minimal one. Comparisons between mature production harnesses running the same model tell a narrower story. In HarnessTax, seven models ran through Claude Code, Codex and Pi: the harness barely moved success rates but moved cost by up to five times, and the most elaborate harness started each task with more than ten times the context of the leanest (Pan et al.). A second study reran every configuration unchanged and found that swapping one production harness for another changed about as many task outcomes as running the same one again, with no harness ahead across all models (Liu and Han). So the environment matters in three different ways, and only one of them shows up reliably on a leaderboard. A broken environment hides what the model can do. A heavy one makes the same answer cost more. And a governed one decides what the agent may touch, what it leaves behind and who can reverse it, which no benchmark scores at all.

#### [HTX.02] Custo por tarefa resolvida e contexto inicial como métricas de primeira classe · A

- **Arquivos:** Parte 4 (indicadores), `playbook/execution-receipt.md`, `playbook/agent-registry.md`.
- **O que mudar:**
  - a Parte 4 já recomenda custo por tarefa concluída, por agente e por versão do harness. Acrescentar o tamanho do contexto inicial (instruções, esquemas de ferramentas, descrições de MCP) como métrica de causa, porque S15 o aponta como diferença central e o próprio ECC avisa que descrições de MCP podem consumir mais da metade da janela;
  - ligar a MEM.04 (contexto injetado pequeno) e a ECO.01.
- **Fontes:** S15, S19.

#### [HTX.03] Regra de avaliação: harness só se julga com o modelo, e ao lado de uma nova rodada · A

- **Arquivos:** `playbook/rollout-path.md` (já pede sucesso consistente em k execuções idênticas, pass^k, antes de N2); `playbook/tier-diagnostic.md`; guia compacto (introdução, onde explica como escolher ferramentas); VDSE Playbook, bloco "Critérios para escolher um harness", fora deste repositório.
- **O que mudar:** duas regras, com fonte:
  1. nenhum harness é melhor em abstrato; avaliar o par harness e modelo na própria carga de trabalho;
  2. toda diferença de harness é relatada ao lado de uma nova rodada sem mudança, e só conta se for maior que ela.
- **Fontes:** S15 (recomendações), S17.
- **Observação para o VDSE:** o bloco "Por que não há ranking aqui" já diz que os placares medem o par modelo e harness. S15 e S17 viram as fontes primárias dessa frase.

#### [HTX.04] O argumento de negócio, para o leitor executivo · M

- **Arquivos:** Parte 4, seção de custo; ensaio da empresa agêntica, se o autor quiser.
- **O que mudar:** um parágrafo que traduza custo de harness em margem bruta e em velocidade de crescimento, a partir de S16. Duas condições:
  - os números citados vêm de S15;
  - o exemplo de margem é apresentado como ilustração do próprio Tunguz.
- **Ideia central a reter:** a rota para um modelo mais barato só é segura quando se sabe quais tarefas ele resolve, e esse conhecimento vem de observar muitas execuções do mesmo trabalho. É o argumento do MEDIR (sensor e registro antes de autonomia) dito em linguagem de margem.

#### [HTX.05] Meta-evolução: o R na escala do escritório · B

- **Arquivos:** Parte 4 (ciclo trimestral do escritório, D10), ensaio da empresa agêntica.
- **O que mudar:** uma frase, citando S14 como proposta conceitual sem evidência. O escritório de agentes melhora não só cada harness, mas o próprio protocolo de Reforçar ao longo do portfólio (laço externo).
- **Cuidado:** S14 não tem resultados. Citar como hipótese de trabalho, nunca como achado.

#### [HTX.06] Abrir os estudos convergentes antes de citar · A

Abrir e registrar com status V ou P:
- a página do estudo HarnessTax (`harnesstax.github.io`), para afiliações, testes de significância e dados;
- arXiv:2611.12122, que a cobertura descreve como UC Berkeley, Northwestern e UIUC, 9 de novembro de 2026, com custo até 2,6 vezes, chamadas de ferramenta encarecendo até 26 vezes e só 27% das saídas de ferramenta usadas (números de fonte secundária);
- arXiv:2609.11987, sobre harness neutro custando 1,3 a 1,6 vez mais por tarefa resolvida no Opus 4.8 (visto em resumo de busca);
- arXiv:2609.33812 e arXiv:2607.22585;
- o paper da Universidade de Shandong citado pela VentureBeat, para confirmar se é S17.

Só depois decidir quais entram em HTX.01 e HTX.02.

---

## 4. Plano de execução em ondas e checklist

A ordem segue a regra do projeto: sensores primeiro, e cada onda usa o que a anterior deixou pronto.

| Onda | Itens | Depende de | Pronto quando |
|---|---|---|---|
| 0 · Higiene e fontes | PND.01, PND.02, PND.03, TK.03, TK.08, SRC.01, SRC.02, SRC.03, HTX.06 | nada | Anterioridade decidida; primários abertos e marcados V ou P; `upstream.json` atualizado; `STATUS` em dia |
| 1 · Reforçar | R.01, R.02, R.03, R.05, R.06 | Onda 0 (S1 e S2 lidos) | Parte 2 com o protocolo nas três línguas; modelo `harness-change-record.md` no playbook; D11 em Mermaid e SVG |
| 2 · Delegar e Inspecionar | DLG.01 a DLG.04, SPC.02, SPC.04, SEC.04 | Onda 0 (primários do Google) | Tabela de padrões publicada; regra do revisor em contexto novo; contrato com "pronto" executável |
| 3 · Memória, economia e evidência | MEM.01 a MEM.05, ECO.01 a ECO.03, HTX.01 a HTX.05 | Onda 1 (R.05 liga memória e R); HTX.06 da onda 0 | Camadas e modos de falha na Parte 2; quatro mecanismos de custo; Parte 1 qualificada; custo por tarefa resolvida e contexto inicial como métricas |
| 4 · Mapear e spec | SPC.01, SPC.03 | Onda 2 (DLG.02) | `intake-briefing` com a passagem para `SPEC.md` nas três línguas; `STANDARDS` com a condição de enforcement |
| 5 · Ponte VDSE e normas | VDS.01 a VDS.06, SEC.01 a SEC.03 | Ondas 1 e 2 | Casos C23 a C30 citados; tabelas de maturidade e de POPs; ISO/IEC 27002; VDSE renomeado no outro repositório |
| 6 · Guia compacto, piloto e fecho | TK.01, TK.02, TK.04, TK.05, TK.06, TK.07, R.04, MEM.04, PND.04 | Ondas 1 a 5 | Fichas novas; piloto `HCR-0001` registrado; diário de bordo regenerado; `NEXT-STEPS` item 8 fechado |

**Checklist ao fim de cada onda**

1. Corpo EN, depois PT e ES.
2. Build de cada página afetada.
3. `python build/check_all.py` sem achado novo; `check_known.json` só encolhe.
4. Links e âncoras conferidos, inclusive os novos de `harness-sources.html`.
5. Glossário em ordem alfabética nas três línguas.
6. Diário de bordo regenerado.
7. `STATUS` e `NEXT-STEPS` atualizados nas três línguas.
8. Commit por onda, com mensagem que cite os identificadores (por exemplo, "Onda 1: R.01 a R.03, R.05, R.06").

**Done when:** todo item deste plano foi aplicado ou recusado com motivo escrito, e as decisões da seção 5 estão registradas em `STATUS.md`.

---

## 5. Decisões que pedem o autor

| # | Item | Pergunta | Recomendação |
|---|---|---|---|
| D1 | PND.01 | O MEDIR é anterior ao artigo de 29 de agosto? | Conferir a data de criação do chat e dos rascunhos antes de qualquer outra onda |
| D2 | VDS.02 | Aprovar a tabela de tetos de autonomia por nível do VDSE? | Aprovar como teto, nunca como equivalência |
| D3 | SEC.03 | Pedir autorização para o caso real anonimizado? | Sim, com revisão do texto pela organização |
| D4 | SPC.01 | Estender a `intake-briefing` ou criar `spec-interview`? | Estender |
| D5 | SPC.03 | Exigir enforcement nomeado para toda regra inegociável de skill? | Sim |
| D6 | R.04 | Rodar o piloto do R no próprio repositório? | Sim, um mecanismo por vez |
| D7 | MEM.04 | `AGENTS.md` continua importado inteiro no `CLAUDE.md`? | Testar um `CLAUDE.md` curto como parte do piloto R.04 |
| D8 | TK.02 | Instalar o Diagram Design? | Instalar só depois da auditoria e testar no D11 |
| D9 | HTX.01 | Qualificar a tese de acerto da Parte 1 (e do README)? | Sim: separar acerto, custo e governança |
| D10 | TK.07 | Só citar o ECC, ou também testar o AgentShield? | Citar; testar o AgentShield num repositório de teste antes de qualquer CI real |

---

## 6. O que não fazer

- Não citar posts do X como fonte primária de fato. S6 vira S2; S5 vira S5a a S5k.
- Não promover fonte P para V sem leitura na fonte primária.
- Não instalar o Paperclip, nem adotar a ideia de "empresa sem humanos" como direção do MEDIR.
- Não usar nome, setor identificável ou pessoas da organização do caso real.
- Não pedir revisão que "ache problemas" sem spec e sem o "skip style".
- Não usar estrelas do GitHub como argumento de qualidade.
- Não criar uma Parte 5. Tudo neste plano cabe nas quatro partes, no playbook e no guia compacto.
- Não traduzir "harness" nem "MEDIR". Não usar travessão nem en dash.
- Não reabrir as nove ondas fechadas em 5 de outubro, salvo os itens retidos (PND.02).
- Não atribuir a S14 o estudo de Berkeley nem qualquer número: S14 não tem resultados.
- Não citar o 71% como achado do estudo HarnessTax. É cálculo de S16 sobre os dados de S15, e deve ser atribuído assim, se for usado.
- Não afirmar que um harness é melhor que outro sem dizer com qual modelo e sem uma nova rodada de comparação.
- Não instalar o ECC inteiro.

---

## 7. Fila aberta para novas indicações

O autor anunciou mais indicações. Cada uma entra aqui antes de virar item, seguindo cinco passos:
1. **Registrar** a indicação nesta tabela, com a data em que chegou.
2. **Abrir a fonte no próprio endereço** e registrar o status (V, P ou N) em `sources/inventory.md`. Post de rede social nunca é fonte primária: localizar o estudo ou o repositório que ele cita. Se a página exigir login ou navegador, registrar como pendente e pedir ao autor.
3. **Comparar com o repositório e com este plano**, dizendo em uma linha se a fonte conflita, amplia, aprofunda, melhora ou substitui o que já existe.
4. **Criar os itens** com o próximo identificador livre do tema (por exemplo, `[R.07]`) e encaixá-los numa onda.
5. **Atualizar a versão do plano** no cabeçalho e as seções 2, 5 e 8 quando couber.

| # | Indicação | Recebida em | Status | Itens gerados |
|---|---|---|---|---|
| 1 | Google Cloud, 5 padrões de orquestração | 2 dez. 2026 | Processada | DLG.01 a DLG.03, SRC.02 |
| 2 | arXiv:2609.20519 (SoL-Pi) e post do @AnnatarXBT | 2 dez. 2026 | Processada | R.01, R.02, ECO.01 |
| 3 | Artigo do @0xwhrrari | 2 dez. 2026 | Processada | PND.01 |
| 4 | Carrossel com Superpowers, Humanizer, Paperclip e Diagram Design | 2 dez. 2026 | Processada | TK.01 a TK.04, TK.06 |
| 5 | Anthropic, *The Components of Agent Memory* | 2 dez. 2026 | Processada | MEM.01 a MEM.05, R.05, DLG.04 |
| 6 | Claude Code, *Best practices* (entrevista para SPEC.md) | 2 dez. 2026 | Processada | SPC.01 a SPC.04, DLG.02, ECO.02, SEC.04, TK.05 |
| 7 | Material do VDSE (site, POPs, maturidade, casos) | 2 dez. 2026 | Processada | VDS.01 a VDS.06, SEC.01 |
| 8 | arXiv:2604.21003, *The Last Harness You'll Ever Build* | 2 dez. 2026 | Processada | HTX.05; ampliação de DLG.02 |
| 9 | Tunguz, *The Harness Margin Opportunity* (estudo de Berkeley, 71%) | 2 dez. 2026 | Processada; levou a S15 e S17 | HTX.01 a HTX.04, HTX.06; R.01 e R.02 reforçados |
| 10 | Repositório `affaan-m/ECC` | 2 dez. 2026 | Processada | TK.07, HTX.02 |
| 11 | holdfast (mensagem do autor da skill) | 2 dez. 2026 | Processada; já citada no MEDIR | TK.08 |
| 12 | ... | | | |

**Material do autor para divulgação (não é fonte):** a dica "Antes de pedir pro Claude Code construir, pede pra ele te entrevistar" resume SPC.01 para redes sociais. A frase final, "É o bom e velho briefing. Só que quem pergunta é a máquina", liga a dica à `intake-briefing`. Um post curto pode apontar para a skill e para a Parte 2.

---

## 8. Fontes

Todas lidas em 2 de dezembro de 2026, salvo indicação.

**Papers**
- S1. Zhang, H. et al. *Self-Harness: Harnesses That Improve Themselves.* arXiv:2606.09498v3, 20 ago. 2026. https://arxiv.org/abs/2606.09498 (P: resumo)
- S2. Liu, H. et al. *SoL-Pi: Recursively Scaling Auto-Research Loops for Efficient Agent Harness.* arXiv:2609.20519v1, 17 set. 2026. https://arxiv.org/abs/2609.20519 e https://arxiv.org/pdf/2609.20519v1 (V)
- S5a. Khatua, A. et al. *CooperBench: Why Coding Agents Cannot be Your Teammates Yet.* arXiv:2601.13295, jan. 2026. https://arxiv.org/abs/2601.13295 (V: resumo)
- S5b. Kim, Y.; Liu, X. et al. *Towards a Science of Scaling Agent Systems.* arXiv:2512.08296. https://arxiv.org/abs/2512.08296 (V); versão em revista: https://doi.org/10.1038/s42256-026-01268-y (P: não abriu); blog: https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/
- S5c. Li, H. et al. *When Sub-Agents Work in Parallel: The Promises and Pitfalls of Dynamic Concurrency in Long-Horizon Coding Tasks.* arXiv:2610.10263, 7 out. 2026. https://arxiv.org/abs/2610.10263 (V: resumo)
- S5d a S5k. Ver SRC.02 (P até a leitura).

**Anthropic**
- S3. Martin, L. *The Components of Agent Memory.* Anthropic, 6 nov. 2026. https://www.anthropic.com/research/components-of-agent-memory (V)
- S4. *Best practices for Claude Code.* https://code.claude.com/docs/en/best-practices (V, página viva)
- Referências citadas por S3 para eventual aprofundamento:
  - documentação de memória do Claude Code: https://code.claude.com/docs/en/memory
  - memória dos Managed Agents: https://platform.claude.com/docs/en/managed-agents/memory
  - "dreaming" dos Managed Agents: https://platform.claude.com/docs/en/managed-agents/dreams
  - *Effective harnesses for long-running agents*: https://www.anthropic.com/research/effective-harnesses-for-long-running-agents

**Posts e artigos no X**
- S5. Sugi, YK. *5 agent orchestration patterns backed by research.* Google Cloud, 19 nov. 2026. https://x.com/googlecloud/status/2123428849262248255 (secundária)
- S6. @AnnatarXBT, 22 nov. 2026. https://x.com/AnnatarXBT/status/2124510717013545196 (secundária de S2)
- S7. @0xwhrrari. *Harness Engineering: How to Build AI Agents That Don't Fall Apart.* 29 ago. 2026. https://x.com/0xwhrrari/status/2093685107534000560 (ver PND.01)

**Repositórios**
- S8. https://github.com/obra/superpowers
- S9. https://github.com/blader/humanizer
- S10. https://github.com/cathrynlavery/diagram-design
- S11. https://github.com/paperclipai/paperclip

**Versão 0.2: efeito e custo do harness**
- S14. Seong, H.; Yin, L.; Zhang, H. (Sylph.AI). *The Last Harness You'll Ever Build.* arXiv:2604.21003v1. https://arxiv.org/html/2604.21003v1 (V; sem resultados empíricos)
- S15. Pan, M. Z.; Yang, S.; Arabzadeh, N.; Chiang, W.-L.; Stoica, I.; Zaharia, M. *HarnessTax: How Much Does the Harness Matter for Coding Agents?* Arena, 16 set. 2026. https://arena.ai/blog/coding-agents-harness-tax/ (V); estudo: https://harnesstax.github.io/ (a abrir)
- S16. Tunguz, T. *The Harness Margin Opportunity.* 17 set. 2026. https://tomtunguz.com/the-harness-margin-opportunity/ e https://x.com/ttunguz/status/2100652565268717750 (secundária com cálculo próprio)
- S17. Liu, Y.; Han, Z. *What Does a Harness Buy? Tokens, Mostly.* arXiv:2610.04433, v2 de 19 nov. 2026. https://arxiv.org/abs/2610.04433 (V: resumo)
- S18. A abrir (HTX.06):
  - https://arxiv.org/abs/2611.12122
  - https://arxiv.org/abs/2609.11987
  - https://arxiv.org/abs/2609.33812
  - https://arxiv.org/abs/2607.22585
  - VentureBeat, *A coding agent's harness can triple its cost without making it more accurate*: https://venturebeat.com/ai/a-coding-agents-harness-can-triple-its-cost-without-making-it-more-accurate-study-finds/
- S19. https://github.com/affaan-m/ECC
- S20. https://github.com/AndreAlmeidaDC/holdfast e https://raw.githubusercontent.com/AndreAlmeidaDC/holdfast/master/references/version-check.md

**Material do autor e casos**
- S12. VDSE: https://vdse.aboutdigital.com.br; repositório `tecosodreaboutdigital/vdse`; catálogo `VDSE-casos-reais-faca-evite.md`, segunda revisão, 1º dez. 2026. Links dos casos C23 a C30 na tabela de VDS.01.
- Especificação anterior: `docs/harness-medir-mudancas-consolidadas 05Out.md`.
- Supabase, Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security (a abrir, SEC.02)
