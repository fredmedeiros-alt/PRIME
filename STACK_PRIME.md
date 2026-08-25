# STACK DO MÉTODO PRIME

**Levantamento de projetos open source do GitHub cruzados com as frentes de trabalho ativas.**

Autor da pesquisa: Claude Code, a pedido de Dr. Frederico Medeiros
Data dos dados: 2026-08-25 (contagens lidas da API do GitHub)
Total: 20 projetos · 1.398.024 estrelas somadas · 6 frentes cobertas

---

## SUMÁRIO

1. [Frentes de trabalho identificadas](#1-frentes-de-trabalho-identificadas)
2. [Os vinte projetos](#2-os-vinte-projetos)
3. [Menções que ficaram de fora](#3-menções-que-ficaram-de-fora)
4. [Método e ressalvas](#4-método-e-ressalvas)

---

## 1. FRENTES DE TRABALHO IDENTIFICADAS

Levantadas a partir dos três repositórios da conta `fredmedeiros-alt` e dos serviços
conectados à sessão. O repositório `PRIME` está vazio (README de 7 bytes), então a
evidência concreta veio do `Aula-01` — que carrega o **PRIME FLIX · Playbook de Produção**,
40 KB de especificação operacional — e do `otimiza-mac`.

| Frente | Nome | Evidência |
|---|---|---|
| **A** | Geração de decks PPTX | playbook §7 — `generate_prime_deck.py` (~2.400 linhas), python-pptx, Pillow, pyyaml |
| **B** | Curadoria científica bilíngue | playbook §5 — `PAPERS_DB`, `papers_titles`, `papers_overrides` + Elicit conectado |
| **C** | Gravação, narração e pós-produção | playbook §2.3, §6.1, §10.4 + Higgsfield conectado |
| **D** | Roteiro e escrita de base | playbook §1.4, §11 + `aula 01.html` (Word, 37 páginas, 5.707 palavras) |
| **E** | Distribuição B2C e marketing | playbook §1.1–1.2 + protótipo `index.html` com quiz e player |
| **F** | Infra local: Mac e IA privada | `otimiza-mac/README.md` |

### A · Geração de decks PPTX

Pipeline em Python que lê Markdown com frontmatter YAML e emite decks de 15–17 slides:
capa com foto, KPI hero, oito slides de CRM progressivo com transição Morph injetada via
XML bruto, cards de papers com posicionamento dinâmico, cinco variantes do slide 7.
Meta declarada: 8 módulos × 12 aulas = 96 aulas.

### B · Curadoria científica bilíngue

Biblioteca de papers com título em inglês + tradução em português, autores, revista, ano,
KPI numérico e "Score PRIME". Hierarquia de fontes com `papers_ancora`, extração automática
do corpo do Markdown, overrides, extras e deduplicação entre slides. Regra: pelo menos um
paper pós-2020 por aula.

### C · Gravação, narração e pós-produção

Aulas faladas de 30–45 minutos, gravadas em um dia de estúdio por módulo, sobre os decks.
Seis "tons visuais" de fotos com regras de distribuição. Cadência-alvo: um módulo a cada
duas semanas, curso completo em ~16 semanas.

### D · Roteiro e escrita de base

Doze Markdowns por módulo, cada um com abertura, estatística-âncora, mecanismo, base
científica, protocolo mínimo viável, palavra-chave, palavra destravadora e ponte. Há também
material longo em Word.

### E · Distribuição B2C e marketing

PRIME FLIX é a marca B2C para público leigo; PRIME SLIM é a primeira linha. Público-alvo
definido: mulheres de 35 a 50 anos, formação fora da saúde. Precisa de recortes curtos,
publicação social e uma página de entrega do curso.

### F · Infra local: Mac e IA privada

Repositório dedicado a "scripts, automações e configurações para otimização de performance
e manutenção de sistemas macOS, utilizando assistência de IA via Claude Code". Está só com
o README — é a frente mais aberta das seis.

---

## 2. OS VINTE PROJETOS

A numeração 01–20 é a lista enumerada; a ordem **dentro** de cada frente é por proximidade
do processo real descrito no playbook, não por estrelas.

### Frente A · Geração de decks PPTX — 5 projetos · 234.786 ★

#### 01 · [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) — 49.289 ★ · Python

**O que faz.** Gera apresentações PowerPoint de verdade a partir de documentos ou de um tema —
formas nativas, transições e animações, gráficos e tabelas com dados reais — e produz narração
em áudio a partir das notas do apresentador. Aceita templates `.pptx` próprios como base.

**Por que serve.** É o único projeto grande da lista que resolve exatamente o problema do
`generate_prime_deck.py`: formas nativas e animação, não imagem achatada. A narração a partir
das notas atinge direto o gargalo do ciclo — o dia de estúdio. Vale ler como referência de
arquitetura antes de escrever o pipeline do M3.

#### 02 · [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) — 29.227 ★ · C#

**O que faz.** Lê, edita e automatiza Word, Excel e PowerPoint por linha de comando, em binário
único, sem precisar do Office instalado. Construído para que agentes de IA operem os arquivos.

**Por que serve.** Resolve a etapa §8.3, validação pós-geração. Hoje a validação de layout
("bottom ≤ 7.5″") acontece de dentro do Python; com isto o Claude Code abre o `.pptx` gerado,
inspeciona e corrige. Também traz a aula 01 em Word para o fluxo Markdown.

#### 03 · [slidevjs/slidev](https://github.com/slidevjs/slidev) — 48.223 ★ · TypeScript

**O que faz.** Cada `---` no Markdown é um slide. Temas, componentes, animações, modo
apresentador com notas, gravação embutida, exportação para PDF, PNG e SPA.

**Por que serve.** É a rota mais curta do Markdown de aula para um deck bonito, sem as ~2.400
linhas de Python. O sistema visual (Oswald + Inter, fundo preto, dourado) cabe num tema Slidev
e passa a ser um arquivo de CSS. Contrapartida honesta: perde-se a transição Morph nativa do
PowerPoint.

#### 04 · [iamgio/quarkdown](https://github.com/iamgio/quarkdown) — 16.019 ★ · Kotlin

**O que faz.** Markdown com funções, variáveis e lógica. O mesmo fonte gera apresentação, PDF
de artigo, site estático ou livro, mudando só o alvo de saída.

**Por que serve.** É a materialização da ideia central do playbook: o Markdown da aula como
contrato único. Da mesma fonte sairiam o deck, a apostila em PDF e a página web do módulo —
sem manter três versões em divergência.

#### 05 · [3b1b/manim](https://github.com/3b1b/manim) — 92.028 ★ · Python

**O que faz.** Motor de animação criado pelo 3Blue1Brown para vídeos explicativos: objetos
declarados em código, transformados por transições contínuas, renderizados em vídeo.

**Por que serve.** Os oito slides de CRM progressivo (1/8 → 8/8) e a variante "Jornada dos 60
Dias" são exatamente animação de mecanismo — hoje aproximadas com Morph e Pillow. Em Manim o
CRM vira cena de verdade, exportada como MP4 para dentro do slide.

### Frente B · Curadoria científica bilíngue — 5 projetos · 320.562 ★

#### 06 · [opendatalab/MinerU](https://github.com/opendatalab/MinerU) — 78.465 ★ · Python

**O que faz.** Análise de layout, OCR, tabelas e fórmulas em PDFs complexos, devolvendo
Markdown ou JSON prontos para consumo por programa. Desenhado para literatura acadêmica.

**Por que serve.** É a porta de entrada que falta no `PAPERS_DB`. Hoje título EN, título PT,
autores, revista, ano, KPI e bullets são preenchidos à mão — e o sistema de `papers_overrides`
existe justamente "para papers mal extraídos". Com MinerU o PDF entra como estrutura, e o
override deixa de ser regra.

#### 07 · [docling-project/docling](https://github.com/docling-project/docling) — 65.544 ★ · Python

**O que faz.** Projeto da IBM Research, hoje na LF AI & Data. Converte PDF, DOCX, PPTX, XLSX e
HTML para Markdown ou JSON preservando estrutura, tabelas e ordem de leitura.

**Por que serve.** Complementa o MinerU pelo outro lado: lê *e* escreve os formatos já em uso.
É o caminho para trazer a aula 01 em Word para o padrão Markdown do playbook, e para reler os
`.pptx` já gerados do M1 e M2 conferindo consistência entre módulos.

#### 08 · [zotero/zotero](https://github.com/zotero/zotero) — 15.059 ★ · JavaScript

**O que faz.** Coleta, organiza, anota e cita fontes de pesquisa. Guarda os metadados canônicos
— autores, revista, ano, DOI, tipo de estudo — e sincroniza entre máquinas.

**Por que serve.** O `PAPERS_DB` é um dicionário Python que reinventa o que o Zotero já faz, e a
meta-regra de curadoria por recência (§5.7) depende de metadados confiáveis. Zotero como fonte
da verdade, exportando para o formato do pipeline, elimina a digitação dupla.

#### 09 · [windingwind/zotero-pdf-translate](https://github.com/windingwind/zotero-pdf-translate) — 11.619 ★ · TypeScript

**O que faz.** Plugin que traduz PDF, EPUB, páginas, metadados, anotações e notas para o idioma
alvo, com mais de vinte serviços de tradução à escolha.

**Por que serve.** É o projeto mais cirúrgico da lista. O sistema bilíngue (`title_en` +
`title_pt` com lookup em `papers_titles`) existe porque o slide mostra o título em inglês em
negrito e a tradução em itálico abaixo. Isto gera a coluna PT direto na biblioteca, no momento
da leitura.

#### 10 · [open-webui/open-webui](https://github.com/open-webui/open-webui) — 149.875 ★ · Python

**O que faz.** Interface de IA auto-hospedada que conversa com modelos locais ou de API e faz
RAG — responde citando os documentos carregados. Múltiplos usuários e suporte a MCP.

**Por que serve.** Vira o balcão de consulta da própria biblioteca. Com os papers do PRIME
indexados, a pergunta ao escrever o M3 · Sono deixa de ser "o que eu me lembro de ter lido" e
passa a ser busca com citação. Sozinho já cobre a etapa §8.1: "pelo menos um paper pós-2020
entre os âncoras".

### Frente C · Gravação, narração e pós-produção — 4 projetos · 235.323 ★

#### 11 · [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) — 63.625 ★ · C

**O que faz.** Decodifica, codifica, transcodifica, corta, filtra e empacota praticamente
qualquer formato de mídia por linha de comando. Está por baixo de quase todo editor e player.

**Por que serve.** Doze aulas de 30–45 minutos por módulo são horas de mídia por ciclo de duas
semanas. Normalizar áudio, cortar silêncios, queimar legenda, gerar as versões 16:9 e 9:16 é um
script de cinco linhas rodando em lote — não trabalho manual repetido 96 vezes.

#### 12 · [remotion-dev/remotion](https://github.com/remotion-dev/remotion) — 57.316 ★ · TypeScript

**O que faz.** Vídeo escrito como componentes React: o Remotion renderiza cada quadro e monta o
MP4. Vídeo passa a ser código versionado, com dados por parâmetro e centenas de variações.

**Por que serve.** É o "vídeo-slide" do playbook levado ao fim. Hoje o deck é gerado e depois
gravado por cima; com Remotion o próprio Markdown da aula — frontmatter, papers, protocolo —
vira vídeo montado, entrando só a voz. As cinco variantes do slide 7 seriam cinco componentes
com uma prop.

#### 13 · [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) — 53.168 ★ · C++

**O que faz.** Porte em C/C++ do Whisper da OpenAI, sem dependências e com aceleração via Core
ML e Metal em Apple Silicon. Gera texto e legendas SRT/VTT a partir de áudio.

**Por que serve.** Duas coisas de uma vez. Legenda para as 96 aulas, obrigatória para
acessibilidade e alcance nas redes. E a transcrição da fala real na gravação, que vira insumo
para a apostila escrita — o inverso do fluxo atual, em que o texto sempre precede a fala. Roda
no Mac, sem enviar áudio para fora.

#### 14 · [RVC-Boss/GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) — 61.214 ★ · Python

**O que faz.** Treina um modelo de síntese de fala convincente com cerca de um minuto de áudio,
com suporte a português. Depois disso, texto entra e áudio sai na voz treinada.

**Por que serve.** Ataca o gargalo declarado do cronograma: o dia 6, gravação em estúdio. Com a
voz treinada, corrigir uma frase errada deixa de exigir voltar ao estúdio. Ressalva que importa
neste caso: para um "programa médico", a autoridade vem de ser você falando — usar para
correções e versões em outros idiomas, não para substituir a narração principal.

### Frente D · Roteiro e escrita de base — 2 projetos · 93.252 ★

#### 15 · [jgm/pandoc](https://github.com/jgm/pandoc) — 46.013 ★ · Haskell

**O que faz.** Converte entre dezenas de formatos — Markdown, DOCX, PDF, HTML, EPUB, LaTeX,
PPTX — com filtros para transformar o documento no caminho. Padrão da área há quinze anos.

**Por que serve.** O Markdown de aula já é o contrato. Com Pandoc ele emite a apostila em PDF,
o EPUB do módulo e o DOCX para revisão de terceiros com um comando por formato. E resolve o
problema oposto: trazer os Word produzidos por outras pessoas para dentro do padrão.

#### 16 · [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) — 47.239 ★ · Markdown

**O que faz.** Conjunto oficial de skills que ensina um agente de código a operar o Obsidian CLI
e os formatos abertos que ele usa — Markdown, Bases, JSON Canvas. Escrito pelo responsável de
design do Obsidian.

**Por que serve.** Doze aulas por módulo são doze Markdowns com frontmatter estruturado — a
definição de um cofre Obsidian. Com estas skills, o Claude Code passa a escrever o M3 · Sono
dentro da convenção: campos obrigatórios preenchidos, arquétipo pedagógico atribuído, variante
do slide 7 escolhida pela regra da §4.8.

### Frente E · Distribuição B2C e orquestração — 2 projetos · 318.710 ★

#### 17 · [n8n-io/n8n](https://github.com/n8n-io/n8n) — 202.383 ★ · TypeScript

**O que faz.** Encadeia mais de 400 integrações — e código próprio quando necessário — em
fluxos com gatilho, condição e repetição. Roda em infraestrutura própria, com nós nativos de IA
e MCP.

**Por que serve.** O §10.4 é um fluxo de sete dias descrito em prosa. Aqui ele vira execução:
Markdown novo no repositório dispara a geração dos decks, a validação de layout, o aviso de QA
e a publicação. É também o lugar certo para a esteira do PRIME FLIX — aula publicada gera
recortes, agenda posts, dispara e-mail para a lista.

#### 18 · [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) — 116.327 ★ · Python

**O que faz.** Fluxo automatizado que parte de um tema ou palavra-chave e monta o vídeo vertical
completo: roteiro, narração por síntese de fala, trilha, legendas queimadas e corte para Reels,
Shorts e TikTok.

**Por que serve.** O nome é infeliz para este contexto, mas o mecanismo é o que falta na frente
E: uma esteira que transforma conteúdo longo em recorte vertical. As duas frases-bumerangue por
aula — palavra-chave e palavra destravadora — são 192 ganchos já escritos, esperando virar vídeo
curto. Usar o pipeline com o seu texto e a sua voz, nunca o gerador de roteiro: alegação clínica
sem paper não passa.

### Frente F · Infra local: Mac e IA privada — 2 projetos · 195.391 ★

#### 19 · [ollama/ollama](https://github.com/ollama/ollama) — 179.402 ★ · Go

**O que faz.** Baixa e serve modelos de linguagem abertos localmente com um comando, expondo
uma API compatível com a da OpenAI. Otimizado para Apple Silicon.

**Por que serve.** Esta é a peça de conformidade, não de custo. Sendo médico, o que envolve dado
de paciente não deveria sair da rede local. Com Ollama, resumir uma evolução, estruturar uma
anamnese ou classificar retorno acontece sem tráfego externo. É também o motor local do Open
WebUI (item 10).

#### 20 · [Hammerspoon/hammerspoon](https://github.com/Hammerspoon/hammerspoon) — 15.989 ★ · Objective-C

**O que faz.** Expõe as APIs internas do macOS a scripts Lua: janelas, aplicativos, teclado,
rede, energia, monitores, sistema de arquivos.

**Por que serve.** É o conteúdo que o `otimiza-mac` anuncia no README e ainda não tem.
Concretamente: um atalho que abre o layout de produção — editor, terminal do pipeline, pasta de
decks — em posições fixas; regras que trocam a configuração quando o monitor do estúdio conecta.
Automação estável, não script de faxina de disco.

---

## 3. MENÇÕES QUE FICARAM DE FORA

Cortados para manter os vinte. Cada um resolveria uma frente, mas perde para alguém já na
lista — ou tem adoção pequena demais para recomendar como aposta principal.

| Projeto | ★ | Por quê ficou fora |
|---|---|---|
| [mifi/lossless-cut](https://github.com/mifi/lossless-cut) | 43.193 | Corta vídeo sem recodificar, em interface gráfica. Perde para o FFmpeg só porque é a versão manual dele. |
| [typst/typst](https://github.com/typst/typst) | 55.670 | Composição tipográfica moderna, no lugar do LaTeX. Se a apostila virar livro impresso, é aqui. Hoje o Pandoc resolve. |
| [paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) | 44.586 | Gestão documental com OCR. Frente do consultório, não do curso — que não aparece nos repositórios. |
| [maziyarpanahi/openmed](https://github.com/maziyarpanahi/openmed) | 5.162 | IA clínica 100% local: entidades médicas e remoção de dados identificáveis, com Apple MLX. Encaixe perfeito no perfil; adoção ainda pequena. |
| [ankitects/anki](https://github.com/ankitects/anki) | 30.031 | Repetição espaçada. As duas frases-bumerangue por aula são cartões prontos — memória de longo prazo entre módulos. |
| [codelitdev/courselit](https://github.com/codelitdev/courselit) | 1.259 | Alternativa aberta a Teachable e Thinkific. É literalmente o produto PRIME FLIX — mas 1,2 mil estrelas é pouco para apostar a loja nele. |

---

## 4. MÉTODO E RESSALVAS

Duas ressalvas a pesar antes de agir sobre esta lista:

1. **O repositório `PRIME` está vazio** — só um README de sete bytes. As frentes descritas vêm
   do `Aula-01` (que guarda o playbook) e do README do `otimiza-mac`. Trabalho em repositórios
   privados ou fora do GitHub não entrou nesta análise, e a leitura das frentes pode estar
   incompleta.

2. **As contagens de estrelas foram lidas da API do GitHub em 2026-08-25** e mudam todo dia.
   Estrelas foram usadas como sinal de manutenção e comunidade, não de qualidade: o
   `zotero-pdf-translate` foi mantido com 11,6 mil estrelas por encaixar exatamente na
   necessidade bilíngue, e projetos muito maiores ficaram de fora por não tocarem nenhuma
   frente.

A busca foi feita por tópico e por limite mínimo de estrelas em cada domínio das seis frentes
— apresentação, análise de documentos, síntese e reconhecimento de fala, geração de vídeo,
automação, macOS, saúde — e depois filtrada por proximidade do que o playbook descreve como
processo real.

---

*Levantamento para Dr. Frederico Medeiros · Método PRIME · PRIME FLIX · 2026-08-25*
