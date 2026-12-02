*Leia em [English](STATUS.md) · [Español](STATUS.es.md).*

# Estado

Situação em 2 de dezembro de 2026. Alguns parágrafos abaixo carregam a própria data anterior porque registram o retrato de uma rodada específica, e ficam como foram escritos.

Publicado em `github.com/tecosodreaboutdigital/harness-medir` (repositório) e `tecosodreaboutdigital.github.io/harness-medir` (GitHub Pages, os arquivos HTML renderizam como página, não só como código-fonte).

**Proteção de branch na `main`, configurada em 30 de agosto de 2026.** Definida direto pela API do GitHub: pull request é exigido pra mergear, pelo menos uma aprovação é exigida, uma aprovação é descartada se um commit novo chegar antes do merge, force push e exclusão da branch estão bloqueados. `enforce_admins` foi deliberadamente deixado desligado, então o fluxo de push direto do dono do repositório na `main` continua funcionando sem mudança. O efeito real da regra é sobre qualquer contribuição futura vinda de um fork: precisa ser revisada e mergeada à mão, nunca automaticamente, o que já era verdade na prática (`allow_auto_merge` já era `false`, e nenhum colaborador além do dono tem acesso de escrita), mas agora é imposto pelo próprio GitHub, não só por convenção.


### Desde 20 de setembro de 2026

**A especificação de mudanças de outubro, fechada.** `docs/harness-medir-mudancas-consolidadas 05Out.md` (147 mudanças em nove ondas) foi aplicada em 5 de outubro de 2026, onda por onda, e publicada até `9e3610f` em 6 de outubro; o detalhe está em `NEXT-STEPS.md`. Os três itens retidos porque a página de harness engineering da OpenAI devolvia 403 foram resolvidos em 2 de dezembro de 2026, quando a página abriu: o P2.02 e a metade do P2.03 sobre os linters próprios entraram na Parte 2, o P2.17 (legibilidade para o agente) na Parte 2 e no README, e o P2.04 foi recusado, porque citaria um handbook autopublicado sem endereço verificável para um ponto que a tabela de instruções determinísticas e não determinísticas da própria Anthropic faz melhor, e essa tabela entra com o item SPC.02 do novo plano.

**Um segundo plano de ação, adotado em 2 de dezembro de 2026.** `docs/harness-medir-plano-v2-02Dez.pt.md`, versão 0.2, cerca de sessenta mudanças em onze temas, em sete ondas (0 a 6), com dez decisões reservadas ao autor; registrado como item 8 de `NEXT-STEPS.md`. A onda 0 (higiene e fontes) rodou em 2 de dezembro: cada uma das vinte fontes do plano foi aberta de novo no próprio endereço antes de qualquer parte dela entrar numa página, e o resultado, com as correções que impôs ao plano (as datas do S17, as afiliações do HarnessTax, o alcance dos números do CooperBench e do Google, o conjunto reservado do Self-Harness), está em `sources/inventory.md`, rodada de 2 de dezembro de 2026. Oito delas entraram em `harness-sources.html`. A verificação de origem de todo repositório curado foi repetida no mesmo dia: nada está arquivado, uma origem mudou de licença (`rjmurillo/ai-agents`, de MIT para Apache-2.0), e dezesseis das 39 skills instaladas estavam atrás das origens; com a confirmação do operador foram reinstaladas no mesmo dia, e as 39 agora leem idênticas, ver `TOOLS.md`. A busca por nomes de modelos e versões de ferramentas que possam ter envelhecido nas páginas publicadas achou quatro, todos dentro de citações datadas (duas versões do Claude Code que corrigiram uma CVE, dois modelos fixados pelos estudos que os usaram), então nenhum foi mudado.

---

## Pronto

### Reestruturação para inglês primário

O inglês se tornou o idioma de produção primário deste projeto nos dois repositórios públicos em 30 de agosto de 2026, decisão tomada no meio do caminho de um projeto que até então era primeiro-português. Todo documento de governança, o guia compacto e a skill de briefing foram renomeados e reescritos com o inglês na frente, com português e espanhol como traduções completas, e não o caminho inverso. Ver a seção Idiomas de `STANDARDS.md` para a regra em si.

Mecanicamente: `PADROES.md` → `STANDARDS.md`, `ESTADO.md` → `STATUS.md`, `PROXIMOS-PASSOS.md` → `NEXT-STEPS.md`, `FERRAMENTAS.md` → `TOOLS.md`, `fontes/inventario.md` → `sources/inventory.md`, `harness-caixa-de-ferramentas.html` → `harness-toolkit.html`, `docs/diario-de-bordo.html` → `docs/logbook.html`, além dos scripts e arquivos de dados correspondentes em `build/`. Toda referência cruzada nos dois repositórios foi varrida e corrigida, incluindo as URLs absolutas de blob do GitHub que apontavam para os antigos nomes de arquivo de governança e as âncoras prefixadas por idioma que ligam a Parte 2 ao guia compacto. As descrições de commit históricas dentro do diário do projeto foram deliberadamente mantidas citando os nomes de arquivo antigos onde isso era literalmente verdade no momento daquele commit, com uma nota acrescentada onde a renomeação posterior precisava ser reconhecida, para que o diário permaneça um registro fiel, e não um registro arrumado retroativamente.

As peças trilíngues já completas (`harness-p1.html`, `harness-p2.html`, `docs/logbook.html`) tiveram a aba padrão trocada de português para inglês: o atributo `<html lang>`, o botão ativo da barra de idioma e qual `<main>` fica oculto, tudo mudou, tanto nos arquivos já montados quanto nos scripts de montagem que os regeneram, para que uma nova montagem não reverta silenciosamente ao padrão em português.

Uma dica de idioma do navegador foi acrescentada às nove páginas HTML trilíngues: se o idioma do navegador do visitante for português ou espanhol e ainda não corresponder à aba ativa, e nenhum link explícito com prefixo de idioma estiver roteando a página, um pequeno banner dispensável oferece a troca, redigido nesse idioma. Qualquer outro idioma de navegador cai para o inglês sem banner. O GitHub não executa JavaScript dentro do Markdown renderizado, então os doze arquivos do repositório da skill carregam, em vez disso, uma linha estática de navegação de idioma no topo de cada um.

### Diário de bordo

`docs/logbook.html`, trilíngue. Documenta a evolução do próprio projeto: palavras publicadas, tokens consumidos e custo registrado por marco, gerado a partir do git, do transcript real da sessão e de um livro-razão de preço datado, nunca escrito à mão. Ver `build/generate_logbook_metrics.py` e `build/build_logbook.py`. Marcos registrados a partir do histórico completo do repositório, mais o que ainda está em sessão aberta; ver o próprio `docs/logbook.html` para a contagem atual, este arquivo é um retrato, não fica sincronizado com toda regeneração. Rastreamento de custo (`docs/assets/prices.json`) portado em 14 de setembro de 2026 de `milestone-loc-tokens-ai-ledger`, a skill autônoma pra qual este mesmo motor foi generalizado, ver o item 5 do `NEXT-STEPS.md`.

Em 20 de setembro de 2026 o gerador ganhou o resto da evolução dessa skill. Um marco congela os tokens separados por modelo e por TTL de cache (`tokens_split`), e uma execução normal nunca reabre os tokens de um marco já gravado, porque eles vêm de transcrições que o Claude Code apaga depois de `cleanupPeriodDays`, 30 dias por padrão. Palavras e linhas ficam congeladas por hash de commit sob uma impressão digital das regras de contagem, então uma execução normal leva cerca de um segundo onde levava de oito a quinze minutos. O `--enrich`, com prévia em `--dry-run`, migrou os 79 marcos gravados antes do corte, cada um com a trava de igualdade exata dos quatro contadores originais contra as transcrições, e os 14 com custo gravado foram de US$77,79 para US$83,17, com todo valor anterior guardado. O gerador nunca tinha lido transcrições de subagentes (cerca de 257 milhões de tokens em 20 de setembro); agora elas são capturadas por marco, precificadas por modelo e contadas nos totais, nos gráficos e no custo, com a sobreposição com o diário de outro repositório declarada no próprio diário, ver o item 6 do `NEXT-STEPS.md`.

### Parte 1 · O melhor modelo do mundo dentro de uma empresa sem processo

`harness-p1.html`

Trilíngue completa, onze seções numeradas mais "Onde você está", três diagramas, termos ligados ao glossário compartilhado. Cerca de 3.700 palavras em português, 3.620 em inglês, 3.740 em espanhol, contadas com o contador do próprio diário de bordo em 5 de outubro de 2026.

Conteúdo: cena de abertura com a diretora, o que é um harness, a analogia da delegação, a linhagem histórica com correção da atribuição do termo, quatro estudos de caso com números, o ciclo MEDIR, a tabela de equivalências com o vocabulário de qualidade, as faixas N0 a N3, riscos em nível de conselho, checklist de doze perguntas.

Barra de série e bloco "Onde você está" já implementados.

### Parte 2 · Guias e verificadores: como um agente aprende a se corrigir

`harness-p2.html`

Trilíngue completa desde 30 de agosto de 2026. Quatorze seções numeradas mais uma, três diagramas, termos ligados ao glossário compartilhado. Cerca de 5.340 palavras em português, 5.510 em inglês, 5.580 em espanhol, contadas do mesmo modo em 5 de outubro de 2026.

Reescrita por completo depois de uma primeira versão descartada. A versão descartada falhava por abandonar a personagem, não fazer histórico da parte 1, e organizar por conceito em vez de pelo ciclo.

Conteúdo: abre na quarta semana com a diretora tendo escrito o guia inteiro e o sistema liberando a nota de um fornecedor descredenciado. Seções ancoradas em Equipar, Delegar e Inspecionar, com Reforçar no fim. Inclui a matriz de guias e verificadores, a comparação entre uma mensagem de erro que ensina e um alarme, o truque do limiar, a unidade de durabilidade, três exemplos completos com um SKILL.md real, as classes de ambiente cruzadas com as faixas, e a limpeza como cadência.

Tradução ao inglês em grafia britânica, ao espanhol por "tú". MEDIR e harness mantidos como nomes próprios nos três idiomas, conforme `STANDARDS.md`. Os exemplos de skill (nomes de arquivo, campos, valores) também foram traduzidos, não só a prosa ao redor.

O JavaScript de troca de idioma da parte 1 e da parte 2 ganhou roteamento por âncora: um link como `harness-p1.html#en-opening` agora seleciona a aba certa antes de rolar, em vez de sempre abrir na aba padrão. Sem esse ajuste, um leitor em inglês clicando em qualquer referência cruzada para a parte 1 sempre caía em português.

### Parte 3 · A separação de poderes: o que ele pode fazer, e quem responde por isso

`harness-p3.html`

Trilíngue por completo desde 30 de agosto de 2026. Nove seções, cinco diagramas, todos embutidos e traduzidos por completo. Cerca de 5.400 palavras em inglês, 5.860 em português, 6.060 em espanhol (contadas em 5 de outubro de 2026), contagens próximas entre os três, como se espera de uma tradução de verdade e não um resumo.

Abre com Moffatt contra Air Canada, 2024 BCCRT 149: uma empresa real argumentou em um tribunal real que o chatbot dela era uma pessoa legal separada que responde sozinha, e perdeu, declarado explicitamente como precedente estrangeiro, não brasileiro. A diretora reentra em N2, a uma extensão pequena de recurso de distância de uma resposta não autorizada que teria comprometido a empresa, o eco direto do próprio erro da Air Canada. Tese central: o modelo propõe, a política autoriza, a ferramenta executa, o registro testemunha, quatro funções que não podem morar no mesmo lugar, com o modo de falha nomeado, concentração. A regra de dois (dado privado, conteúdo não confiável, comunicação externa, no máximo duas sem human in the loop) serve de ferramenta operacional da peça, o equivalente da matriz de guias e verificadores da parte 2, ao lado de uma matriz geral de alçada baseada em reversibilidade. Identidade ganha dono nomeado e a distinção entre delegação em nome de e autônoma; injeção é tratada como arquitetura, não configuração; um ponto de reversão registrado antes da execução, não depois, ancora o que precisa estar no registro; o risco de cadeia de suprimento de uma skill de terceiro fecha o gancho que a parte 2 deixou aberto; obrigações legais correm em duas colunas, Brasil (artigo 20 da LGPD, datado como ainda não regulamentado especificamente) e Europa (artigos 12, 14 e 26 do AI Act europeu). As duas obrigações de honestidade que a pesquisa sinalizou são honradas no texto: a origem estrangeira do precedente Air Canada, e a afirmação datada sobre a regulamentação brasileira.

Barra de série e links de glossário e fontes já implementados, conforme a arquitetura compartilhada acima.

### Parte 4 · O escritório de agentes: quantos existem, quem é proprietário de cada um, e quais ainda valem o que custam

`harness-p4.html`

Totalmente trilíngue desde 31 de agosto de 2026. Nove seções, cinco diagramas (D6 a D10, o D10 renderizado agora para esta peça, ver `diagrams/README.md`), todos embutidos e traduzidos por completo, incluindo cada rótulo de SVG, conferido renderizando cada diagrama isolado nas três línguas antes de incorporá-lo ao artigo, sem estouro, sem sobreposição. Cerca de 6.880 palavras em inglês, 7.360 em português, 7.710 em espanhol (contadas em 5 de outubro de 2026), contagens próximas nas três línguas, como se espera de uma tradução de verdade, não de um resumo.

Abre com as 20.225 contas do Instagram tomadas entre 17 de abril e 31 de maio de 2026 por meio de uma única interação mediada por IA que combinou gestão de identidade e recuperação de credencial, o modo de falha por concentração da parte 3 em escala populacional, e não numa única ação. A diretora reentra tocando seis sistemas que todo mundo chama de agente e não consegue responder a pergunta mais simples de um conselheiro: quantos são, e quem é proprietário de cada um. Tese central: o ciclo de vida do agente, seis estados e não passos, distinguido do MEDIR de forma explícita, com as duas transições que quase ninguém implementa, homologação vencida e sem execução no período, ambas levando ao descomissionamento e ambas exigindo decisão humana, nunca automação. Quatro papéis sob uma regra de não acumulação espelham a separação de poderes da parte 3 no plano organizacional, com fonte nova nesta rodada, o Modelo das Três Linhas do Instituto dos Auditores Internos, adotado em 2013. Oito indicadores são declarados explicitamente como síntese, não padrão de mercado, com o indicador de reprovação no portão ancorado na decisão do caso SCHUFA (TJUE, processo C-634/21, dezembro de 2023), exatamente como funciona o fundamento jurídico da parte 3, o fio que amarra as duas peças. Onde o escritório fica busca o precedente da linha de reporte do CISO, com fonte num levantamento de 2026 e a citação do brigadista de incêndio e os aspersores. A restrição explícita atravessa a peça inteira: tudo que ela propõe precisa funcionar numa empresa com sete agentes e uma planilha, ilustrada por uma descrição genérica e sem atribuição do que os painéis de agente de hoje já fazem e as cinco lacunas além desse piso. Fecha com o arco da diretora ao longo das quatro partes e a tabela de fechamento própria da série.

Dez verbetes de glossário acrescentados nesta rodada (escritório de agentes, proprietário do agente, homologador, patrocinador da área, regra de não acumulação, ciclo de vida, matéria escura de identidade, Heinrich, custo por tarefa concluída, Modelo das Três Linhas), nos três idiomas, em ordem alfabética; corrigi-los também consertou cinco bugs de alfabetização preexistentes no glossário em português e um no espanhol, resquício de uma rodada anterior que traduziu termos sem reordená-los. `harness-sources.html` ganhou uma seção da parte 4, 32 fontes incluindo a decisão primária do TJUE ainda não localizada, na mesma marcação V ou P da parte 3.

### Skill intake-briefing

`github.com/tecosodreaboutdigital/intake-briefing`, repositório próprio desde 30 de agosto de 2026, renomeada de `levantando-briefing` nesse mesmo dia, como parte da reestruturação para inglês primário ("levantando" era um verbo comum em português, não um nome próprio estabelecido como MEDIR e harness são). Artefato original do projeto, completo, publicado, MIT. Quatro arquivos, cada um com uma tradução em português e espanhol ao lado: `SKILL.md`, `interview-script.md`, `briefing-template.md`, `README.md`.

Decide se a automação deve existir, antes de discutir como ela funciona. Oito blocos, uma tabela determinística de derivação de faixa, um veredito com três opções incluindo não fazer, e versionamento com comparação bloco a bloco.

Preenche uma lacuna verificada: existe farto material sobre como especificar bem, quase nada sobre como decidir se vale a pena.

Separada do monorepo harness-medir para instalação independente, no mesmo padrão das demais skills citadas no guia compacto. Ativa neste ambiente via cópia local em `.claude/skills/intake-briefing/`, fora do controle de versão, ver `TOOLS.md`.

### O repositório como algo que um agente consegue operar

`AGENTS.md`, `llms.txt` e `toolkit.json`, na raiz do repositório. O `AGENTS.md`, acrescentado em 31 de agosto de 2026 e só em inglês, é o protocolo de operação para qualquer agente de IA que atue no repositório: antes de instalar, recomendar ou citar como atual qualquer skill de terceiros que este projeto cura, buscar a origem dela, classificá-la como atual, defasada, deprecated ou não verificada, e dizer isso na mesma mensagem. Ele nunca deixa o livro-razão datado passar por estado ao vivo. O `llms.txt` indexa o mesmo mapa para um agente que só buscou a URL do site. O `toolkit.json`, acrescentado em 13 de setembro de 2026 e gerado por `build/generate_toolkit_manifest.py`, nunca editado à mão, é a forma legível por máquina da curadoria: 20 entradas hoje, nove coleções, as duas skills próprias do projeto e os nove arquivos de template do playbook, cada uma com um papel e o passo do MEDIR ou a parte que fundamenta, e, para as skills, caminhos de instalação para Claude Code, Cursor, Codex CLI e Google Antigravity. O modo `--check` dele calcula um hash das tabelas de origem, então uma edição em `TOOLS.md`, `sources/inventory.md` ou `playbook/README.md` sem regenerar é pega.

### As verificações do próprio repositório

`build/check_all.py` roda dez checagens de uma vez (travessões, ordem do glossário, texto alternativo dos gráficos do README, `toolkit.json`, links e âncoras, consistência entre partes, fatos repetidos, acentos em português e espanhol, ortografia americana em inglês, paridade entre as línguas) e roda sozinho, por um hook de parada nas sessões de trabalho e por um workflow do GitHub Actions a cada push. Os achados que existiam antes dele estão em `build/check_known.json` e só podem encolher: 331 no dia em que foi escrito, 3 depois da onda 2 da especificação de mudanças, todos em `docs/logbook.html`, onde o diário cita texto anterior e um comentário de código literalmente (ver `NEXT-STEPS.md` item 7). A configuração do hook, o script e os arquivos de workflow são a parte que precisa ser lida por uma pessoa: edições neles pedem confirmação em `.claude/settings.json` e constam de `.github/CODEOWNERS`. As duas coisas são o melhor esforço, não uma trava: um comando de shell ainda consegue escrever nesses arquivos, e a regra de branch que pede pull request deixa um administrador fazer push direto na `main`, coisa em que o push de 5 de outubro de 2026 se apoiou.

### Guia compacto de ferramentas e skills

`harness-toolkit.html`

Reescrito por completo em 30 de agosto de 2026, e traduzido para inglês e espanhol no mesmo dia como parte da reestruturação de idioma, com inglês como aba padrão. Organizado pelos cinco passos do MEDIR, não por categoria de produto. Cresceu de dezessete fichas para 37 fichas de seis campos em sete seções, mais uma seção de diagnóstico de faixa no início para quem chega da parte 1. Cada passo do MEDIR carrega uma crítica registrada, não só uma recomendação.

Distribuição em 2 de dezembro de 2026: Mapear 5, Equipar 4, Delegar 3, Inspecionar 7, Reforçar 4, e duas seções acrescentadas em 31 de agosto de 2026 para o que as partes 3 e 4 defendem, Proteger com 8 e Governar com 6, 37 entradas ao todo. A onda 4 da especificação de outubro acrescentou o modo de planejamento em Mapear, os hooks de ciclo de vida em Inspecionar, a contenção (sandbox, rede e credenciais) em Proteger e o meta-harness, como algo a acompanhar, em Governar, e renomeou "orquestração programada" para "fluxo codificado e runtimes gerenciados". As dezessete originais se distribuíam em Mapear 4, Equipar 3, Delegar 3, Inspecionar 4, Reforçar 3 (intake-briefing, um guia inspirado em Karpathy, c4-skills, especificação antes do código, superpowers, mattpocock/skills, planning-with-files, holdfast, classes de ambiente, orquestração programada com LangGraph, dependency-cruiser, Stryker, Semgrep, sensors-cli, ai-slop-cleaner, limpeza como cadência, coleta de lixo). Acrescentadas desde então: `research` e `milestone-loc-tokens-ai-ledger` em Inspecionar, o pacote de engenharia de contexto em Equipar, `humanizer` em Reforçar, e as doze fichas de Proteger e Governar, entre elas `threat-modeling` e `ai-act-skill`. A `impeccable`, adotada em 30 de agosto, foi retirada em 20 de setembro de 2026 a pedido do operador e não aparece mais no guia, no `toolkit.json` nem no livro-razão, ver `TOOLS.md`. A contagem vem das fichas `<h3>` de `build/body_toolkit_en.html`, não da memória.

Toda ferramenta citada está verificada em `sources/inventory.md`, incluindo três fontes acrescentadas nesta reescrita: Semgrep, LangGraph e GitHub Spec Kit com link direto.

Repositório publicado e público, em `github.com/tecosodreaboutdigital/harness-medir`.

### Preparação das partes 3 e 4

`sources/inventory.md`, `diagrams/`, `STANDARDS.md`, `README.md`, `STATUS.md`, `NEXT-STEPS.md`.

Segue o dossiê de trabalho `docs/harness-p3-p4-briefing.pt.md`, acrescentado em 30 de agosto de 2026 com um diagnóstico estrutural, sete eixos de pesquisa e uma especificação visual de nove diagramas, e completa os três primeiros itens da fila de trabalho dele, bloco D.

Os documentos de governança agora descrevem quatro partes organizadas em torno de um framework de três camadas, construção, operação, governança, atravessadas pelas faixas N0 a N3 como régua comum, em vez de três partes mais dois companheiros. `STANDARDS.md` ganhou uma seção `Diagramas`: todo diagrama nasce como especificação em Mermaid, o SVG inline deriva dele e nunca o substitui, na mesma regra que o próprio dossiê propôs.

`sources/inventory.md` ganhou uma seção nova, 32 fontes distribuídas nos sete eixos de pesquisa do dossiê mais o achado que reformula a abertura da parte 3, todas carregadas com o status V ou P original. Duas trazem uma nota explícita, não só uma letra de status, porque a lacuna que marcam muda o que a parte 3 pode afirmar: a publicação original da Meta sobre a regra de dois nunca foi lida na fonte primária, e o precedente Air Canada usado para abrir a peça é canadense, não brasileiro.

`diagrams/` ganhou nove arquivos SVG independentes, D1 a D9, renderizados a partir das especificações Mermaid do dossiê no sistema visual do projeto, em inglês porque é conteúdo novo e o inglês é escrito primeiro. O vocabulário de governança que a parte 4 precisou, proprietário do agente, homologador, auditor, patrocinador da área, e recibo mantido distinto de registro, foi fixado nesta etapa justamente para que os diagramas e a prosa não se afastassem um do outro. Um décimo, o D10, o laço trimestral do próprio escritório, foi acrescentado assim que a redação da parte 4 confirmou que ele merecia lugar, fechando a seção de indicadores em vez de abrir a peça. Ver `diagrams/README.md` para o índice completo e qual nota de renderização cada arquivo atende.

A fila de trabalho do dossiê está fechada: as partes 3 e 4 estão escritas nas três línguas, e o playbook foi consolidado em 13 de setembro de 2026, ver abaixo.

### Diagramas D1 a D9 validados por renderização, e uma arquitetura de série compartilhada

Fecha a ressalva que a rodada anterior tinha registrado: os nove SVGs independentes (`diagrams/part3/`, `diagrams/part4/`) nunca tinham sido de fato renderizados, só conferidos como XML bem formado. Agora foram, via Chrome headless, e conferidos visualmente. Cinco carregavam bugs reais de coordenada, todos corrigidos na fonte SVG, nenhum na especificação Mermaid por trás, já que nenhum dos cinco era estrutural: o `D3` tinha linhas de conexão saindo do centro de uma caixa e cortando o texto de caixas empilhadas abaixo, corrigido fazendo cada linha sair da borda da caixa mais próxima do destino; o `D4` carregava dois conectores sobrepostos no primeiro losango, um do tamanho certo sem seta, o outro com seta ultrapassando até o interior do losango, unificados num só; a legenda de fechamento do `D5` estourava 82 pixels o canvas de 700px; a linha mais grossa do `D7` cortava direto a caixa `IN OPERATION`, e uma curva cortava `UNDER REVIEW`, ambas rerroteadas, o canvas ganhando 24 pixels de altura; a terceira e a quarta coluna do `D9` se sobrepunham em 40 pixels, dobrando visivelmente uma borda tracejada. `D1`, `D2`, `D6` e `D8` não tinham bug nenhum. Cada SVG ganhou um `.png` correspondente (escala 2x, fundo branco opaco) para publicação no Medium, já que o editor do Medium não renderiza nem SVG inline colado nem HTML arbitrário.

Em paralelo, a série ganhou a navegação de topo que estava faltando desde a reestruturação para quatro partes: um componente único compartilhado `.topbar`, uma linha só, centralizado, fixo ao rolar, reativo ao seletor de idioma (`PARTE 1 · PARTE 2 · PARTE 3 · PARTE 4 | GUIA COMPACTO · GLOSSÁRIO · FONTES { PT EN ES }`, a página atual em texto simples e uma parte ainda não escrita esmaecida e sem link). Substitui uma barra que antes existia só em `harness-p1.html`, fixa em português independente da aba ativa, alinhada à esquerda, não fixa ao rolar. As seções de glossário e fontes que as partes 1 e 2 carregavam cada uma foram aposentadas em favor de duas páginas novas, compartilhadas e trilíngues, `harness-glossary.html` (56 verbetes consolidados, sem duplicata) e `harness-sources.html` (46 fontes consolidadas, agrupadas em fundadoras e parte 3), e todo link de termo e citação da série agora aponta pra lá. `harness-p1.html`, `harness-p2.html` e `harness-toolkit.html` foram retrofitados; `build_p2.py` e `build_toolkit.py` foram atualizados para reproduzir a mesma barra na próxima regeração, fechando a brecha em que um rebuild desfaria o conserto silenciosamente. Ver as seções `Navegação cruzada` e `Glossário` de `STANDARDS.md` para a regra que isso agora segue.

---

## Estado das traduções e o playbook

### Estado das traduções

| Peça | PT | EN | ES |
|---|---|---|---|
| Parte 1 | pronta | pronta | pronta |
| Parte 2 | pronta | pronta | pronta |
| Guia compacto | pronta | pronta | pronta |
| Parte 3 | pronta | pronta | pronta |
| Parte 4 | pronta | pronta | pronta |
| Skill de briefing | pronta | pronta | pronta |
| Documentos de governança | pronta | pronta | pronta |
| Página do playbook | pronta | pronta | pronta |

Os nove arquivos de template em `playbook/` estão escritos só em inglês. A maior parte dos campos deles é estrutural (uma classe de ação, uma data, um papel nomeado), então servem em qualquer língua, e a peça trilíngue é a página que os explica.

### Playbook

Construído em 13 de setembro de 2026, em `playbook/` (oito templates, nove arquivos) mais `harness-playbook.html` (a explicação voltada ao leitor, completa em inglês, português e espanhol desde 20 de setembro de 2026; até então as abas em português e espanhol eram um esboço honesto de "tradução em andamento"). Deliberadamente estacionado de 31 de agosto até essa data para a série de artigos e o ferramental derivado dela não se confundirem enquanto a série ainda estava sendo terminada, ver o item 3 de `NEXT-STEPS.md` para o detalhe de fechamento. Cada template é rastreável até a parte e a seção que já o fundamenta, nenhum deles uma ideia nova: um modelo de contrato de tarefa, um modelo de skill, um modelo de recibo de execução, uma matriz de risco por faixa, um diagnóstico de faixa, uma trilha de implantação de N0 a N3, e um modelo de registro de agentes mais ata de homologação, abrindo com o D10 como diagrama organizador próprio, uma segunda aparição legítima já que ele já fecha a seção de indicadores da parte 4. Registrado em `toolkit.json` como `kind: "template"`, ao lado dos 38 skills instalados, e amarrado à `.topbar` compartilhada nas oito páginas já existentes, um oitavo item da série ao lado das quatro partes e dos três documentos companheiros.

**Oitavo template, `starter-guides.md`, adicionado em 16 de setembro de 2026.** Quatro guias padrão (reaproveitar antes de construir, casar a solução com o requisito, verificar a documentação atual de uma dependência antes de depender dela, deixar um teste ganhar seu lugar antes de embarcar), fundamentados no lado dos guias da divisão guias-e-verificadores da seção 2 da Parte 2. Diferente dos outros sete, ele não é específico de uma tarefa ou skill: é o único template feito para sair deste repositório, copiado para o `AGENTS.md` ou `CLAUDE.md` de outro projeto antes de existir ali qualquer guia específico de tarefa. O `AGENTS.md` agora aponta pra ele como a forma portável e geral da regra de verificação que já aplica de forma estreita à própria curadoria deste projeto. `harness-toolkit.html` ganhou um parágrafo na seção de abertura "Como usar" nomeando-o diretamente, fechando uma lacuna real: o playbook antes só era alcançável pela topbar compartilhada, nunca citado no corpo do próprio guia compacto.

**Descrições corrigidas, 20 de setembro de 2026.** Conferidas contra o repositório em vez de aceitas. O `harness-playbook.html` agora diz oito templates em nove arquivos onde dizia oito artefatos, registra a data do oitavo template e como ele difere dos outros sete, e nomeia os quatro guias padrão na linha dos guias de partida em vez de descrevê-los de forma genérica (essa linha é também o que o `toolkit.json` carrega como o `role` do template, então foi regenerado). Uma afirmação foi retirada porque o repositório não a sustenta: a página, o `playbook/starter-guides.md` e o `AGENTS.md` diziam que os quatro padrões são o que este projeto mesmo usa, mas não existe `CLAUDE.md` aqui e só o terceiro padrão, verificar uma dependência contra a fonte atual dela, está escrito e é aplicado (como a regra do próprio `AGENTS.md` para a lista curada dele). O texto agora diz exatamente isso, e oferece os outros três como padrões a adotar. Se eles são de fato a prática deste projeto por um lugar que o repositório não mostra, restaure a afirmação com uma fonte.

A skill de briefing já é o primeiro artefato operacional dele.

---

## Decisões tomadas que não devem ser revertidas sem motivo

**MEDIR continua escrito como uma palavra só, sem pontos entre as letras, decisão tomada em 31 de agosto de 2026.** O autor propôs `M.E.D.I.R.` para deixar a sigla mais clara logo no primeiro encontro. Considerado e deixado de lado: MEDIR também é o verbo comum medir, e só soa como essa palavra de verdade, pronunciável e perfeita tematicamente para um projeto sobre medir o comportamento de agentes, porque está escrita como uma palavra só. Letras separadas por ponto forçariam a leitura letra por letra e perderiam isso. Duas correções mais leves entraram no lugar, que resolvem o objetivo real (clareza desde o primeiro encontro, em qualquer peça que o leitor pouse primeiro) sem esse custo: a palavra MEDIR agora carrega a dica de glossário e o link padrão na primeira menção nas partes 2, 3, 4 e no guia compacto (antes não carregava, era o único verbete de glossário sem esse tratamento), e a parte 1 e o README dizem explicitamente, nas palavras do próprio leitor, que MEDIR é o verbo medir. Ver o verbete MEDIR em `harness-glossary.html` e a abertura de `README.pt.md`.

**O inglês é o idioma de produção primário deste projeto, decisão tomada em 30 de agosto de 2026,** para os dois repositórios públicos, mesmo que a conversa de trabalho com o autor continue em português. Ver a seção Idiomas de `STANDARDS.md`.

**O termo harness não é traduzido.** Mantido em inglês pela mesma razão que ninguém traduziu kaizen, kanban ou poka-yoke. As alternativas arnês, arreio, cabresto e sela (equivalentes aproximados em português que evocam contenção) foram descartadas: uma metáfora de contenção vende a ideia errada para um leitor que já teme perder o controle.

**A atribuição correta do termo é Mitchell Hashimoto, fevereiro de 2026,** não Andrej Karpathy. Karpathy cunhou vibe coding e popularizou context engineering, e o nome dele aparece corretamente nesses contextos.

**Inspecionar, e não Instrumentar, para o passo I.** Instrumentar é tecnicamente mais preciso e coerente com o argumento de que qualidade não se inspeciona no fim da linha, mas Inspecionar é o termo do repertório do próprio autor e a sigla depende dele.

**Exemplos na escada indivíduo, equipe, área.** Não usar "empresa" nem um nível acima de área.

**A cena de abertura é composta,** não real, e isso é declarado no rodapé de cada peça. Se surgir um caso real anonimizado do ecossistema do autor, substituí-la melhoraria bastante o texto.

**O guia compacto vive separado dos artigos,** com data de revisão visível, porque envelhece mais rápido.

**O repositório da skill é renomeado para intake-briefing, e não mantido como levantando-briefing.** Diferente de harness e MEDIR, "levantando" nunca foi estabelecido como nome próprio que o leitor precisasse aprender, era simplesmente o verbo em português para a função da skill, por isso ele se traduz em vez de ficar fixo.

**A série tem quatro partes, não três, organizadas em torno de três camadas, construção, operação, governança, atravessadas pela régua N0 a N3, decisão tomada em 30 de agosto de 2026.** Uma quarta camada foi considerada, para abrigar a própria régua, e descartada: N0 a N3 já cumpre esse papel, e um segundo eixo duplicaria vocabulário sem ganho. Ver `docs/harness-p3-p4-briefing.pt.md`.

**O vocabulário de governança da parte 4 é fixado antes da prosa:** proprietário do agente, homologador (o estado é homologado), auditor, patrocinador da área, e recibo mantido distinto de registro. Fixado na etapa de renderização dos diagramas, justamente para que os arquivos SVG em `diagrams/` e o texto futuro do artigo não se afastem um do outro. Termo ajustado de "dono do agente" para "proprietário do agente" em 31 de agosto de 2026, por registro, não por erro de tradução; diagramas SVG e prosa foram atualizados juntos, na mesma rodada, ver revisão de português.
