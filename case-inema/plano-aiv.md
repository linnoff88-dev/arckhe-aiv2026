# Plano AIV ê¢â¬â AI Visibility do ARCKHê (War Game F0ê¢â¬âF4)

*VersêÂ£o 1.0 êÂ· 2026-07-10 êÂ· Escrito para um agente comeêÂ§ando do zero, sem contexto anterior.*

---

## PreêÂ¢mbulo

### O que êÂ© este projeto

O **AIV** (AI Visibility) êÂ© o programa que torna o **ARCKHê** ê¢â¬â plataforma brasileira de formaêÂ§êÂ£o prêÂ¡tica em IA, agentes e automaêÂ§êÂ£o, criada por Nei Maldaner ê¢â¬â **encontrêÂ¡vel, citêÂ¡vel e recomendêÂ¡vel por sistemas de IA** (ChatGPT, Claude, Gemini, Perplexity, Google AI Overviews), e que instala no site um **agente de chat comercial** que guia visitantes, qualifica interesse e captura leads.

O ARCKHê êÂ© o cliente-zero. O resultado documentado vira case e depois produto vendêÂ¡vel ("CatêÂ¡logo de Conhecimento para IA" / auditoria AEO-GEO) para outras empresas.

### Contexto que vocêÂª (agente executor) precisa saber

- **Portal ARCKHê** = `ARCKHê AI`, projeto Next.js no Vercel (repo prêÂ³prio do portal).
- **Este repo** = o repo privado do programa AIV. Todo o conteêÂºdo do AIV vive aqui.
- **Publicar = commit + push.** O deploy êÂ© automêÂ¡tico (webhook git ê¢â â Vercel / GitHub Pages). **Nunca** interagir com o dashboard do Vercel, nem re-disparar deploys, nem monitorar status de deploy. Tarefa termina no push.
- **Autor de todo commit:** a conta oficial do projeto (author E committer).
- **Documentos-fonte** em `doc/`: tese de mercado (`catalogo_conhecimento_ia.md`), estrutura dos catêÂ¡logos (`catalogos_conhecimento_ARCKHê.md`), visibilidade externa (`como_as_ias_publicas_conhecem_o_ARCKHê.md`), prompt original do war game (`prompt-war-game-portugues.md`), proposta aprovada (`proposta-aiv.md`).
- **AprovaêÂ§êÂµes:** mudanêÂ§as de comportamento do agente de chat em produêÂ§êÂ£o exigem aprovaêÂ§êÂ£o explêÂ­cita do Nei. MudanêÂ§as no portal (rewrite, robots) sêÂ£o pontuais e tambêÂ©m passam por ele.

### Por que war game

Este plano **assume que barreiras vêÂ£o aparecer**: indexaêÂ§êÂ£o que nêÂ£o acontece, rewrite que quebra, modelo que alucina, injection, custo estourando. Cada fase declara suposiêÂ§êÂ£o otimista E pessimista, modos de falha com correêÂ§êÂ£o, critêÂ©rios de saêÂ­da **verificêÂ¡veis** (nada fecha "no olho") e orêÂ§amento de tentativas (quando parar de insistir e replanejar). Nenhuma fase êÂ© dada como pronta sem o teste correspondente executado e o resultado real registrado.

---

## Caminho crêÂ­tico

```
F0 DiagnêÂ³stico ê¢ââ¬ê¢ââ¬ê¢âÂº F1 CatêÂ¡logo (50 fichas) ê¢ââ¬ê¢ââ¬ê¢âÂº F2 PublicaêÂ§êÂ£o ê¢ââ¬ê¢ââ¬ê¢âÂº F3 Agente ê¢ââ¬ê¢ââ¬ê¢âÂº F4 Loop
   (2 dias)           (1ê¢â¬â2 semanas)              (1 semana build      (2ê¢â¬â3        (contêÂ­nuo)
                                                  + 2ê¢â¬â6 sem. de       semanas)
                                                  indexaêÂ§êÂ£o em
                                                  paralelo)
```

DependêÂªncias reais (o resto pode sobrepor):

1. **F0 antes de tudo** ê¢â¬â sem baseline, nenhum resultado posterior êÂ© mensurêÂ¡vel.
2. **F1 ê¢â â F2**: as pêÂ¡ginas pêÂºblicas sêÂ£o geradas das fichas. F2 pode comeêÂ§ar com as primeiras 20 fichas prontas; nêÂ£o precisa das 50.
3. **F1 ê¢â â F3**: o agente responde a partir do catêÂ¡logo. F3 pode iniciar o esqueleto têÂ©cnico (Edge Function, tabelas, widget) em paralelo êÂ  F1, mas o **gate de qualidade de conversa** exige ê¢â°Â¥30 fichas revisadas.
4. **A janela de indexaêÂ§êÂ£o da F2 (2ê¢â¬â6 semanas) NêÆO bloqueia F3** ê¢â¬â corre em paralelo.
5. **F4 sêÂ³ liga depois de F3 em produêÂ§êÂ£o** (loop do agente) e de F2 publicada (re-mediêÂ§êÂ£o de share of voice).

O caminho crêÂ­tico de esforêÂ§o humano êÂ© **F1 (revisêÂ£o das fichas)** ê¢â¬â todo o resto êÂ© automatizêÂ¡vel; a revisêÂ£o do Nei nêÂ£o êÂ©. MitigaêÂ§êÂ£o: lotes de 10 fichas.

---

## Stack

| Camada | Escolha | Por quêÂª |
|---|---|---|
| Fonte de conteêÂºdo | Markdown + front matter YAML no repo `aiv/catalogo/` | VersionêÂ¡vel, legêÂ­vel por humano e mêÂ¡quina, êÂ© o formato dos docs-fonte |
| ValidaêÂ§êÂ£o de fichas | Script Node (`scripts/validar-fichas.mjs`) com schema por tipo de ficha | CritêÂ©rio de saêÂ­da verificêÂ¡vel da F1 |
| Site pêÂºblico | HTML estêÂ¡tico gerado por script Node (`scripts/gerar-site.mjs`) ê¢â â pasta `conhecimento/` ê¢â â GitHub Pages | Self-contained, zero dependêÂªncia de build externo, publica por push |
| ExposiêÂ§êÂ£o no domêÂ­nio | **Rewrite no Vercel**: `ARCKHê AI/conhecimento/:path*` ê¢â â `<org>.github.io/conhecimento/:path*` (repo pêÂºblico dedicado, separado do repo do programa que êÂ© privado) | Autoridade AEO acumula em `ARCKHê AI`; conteêÂºdo atualiza sem tocar no portal |
| API de conteêÂºdo | JSON estêÂ¡tico gerado junto com o site (`conhecimento/api/*.json`) | "API" sem servidor: o agente e terceiros consomem os mesmos arquivos |
| CêÂ©rebro do agente | **Claude Haiku** (`claude-haiku-4-5-20251001`) via API Anthropic | Definido no prompt original; custo/latêÂªncia adequados a chat de site |
| Backend do agente | **Supabase Edge Functions** (Deno) ê¢â¬â o navegador **nunca** chama a API do modelo | Definido no prompt original; chave da API fica no servidor |
| PersistêÂªncia | **Supabase Postgres**: `conversations`, `messages`, `leads`, `eval_runs` | Definido no prompt original; alimenta o loop da F4 |
| Widget | Vanilla JS embarcado no portal (1 `<script>`) | Sem framework, sem conflito com o Next.js do portal |
| DiagnêÂ³stico/mediêÂ§êÂ£o | Planilha CSV + relatêÂ³rios MD em `diagnostico/` | ComeêÂ§a manual; automaêÂ§êÂ£o sêÂ³ depois que o processo estabilizar |

## Estrutura do repositêÂ³rio

```
aiv/
ê¢âÅê¢ââ¬ê¢ââ¬ doc/                    # documentos-fonte, proposta, este plano
ê¢âÅê¢ââ¬ê¢ââ¬ catalogo/               # FONTE êÅ¡NICA ê¢â¬â fichas MD+YAML
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ institucional/  ê¢âÅê¢ââ¬ê¢ââ¬ cursos/  ê¢âÅê¢ââ¬ê¢ââ¬ projetos/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ conceitos/      ê¢âÅê¢ââ¬ê¢ââ¬ faq/     ê¢âÅê¢ââ¬ê¢ââ¬ servicos/  ê¢ââê¢ââ¬ê¢ââ¬ cases/
ê¢âÅê¢ââ¬ê¢ââ¬ conhecimento/           # SAêÂDA gerada ê¢â¬â HTML pêÂºblico (GitHub Pages)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ index.html  ê¢âÅê¢ââ¬ê¢ââ¬ <slug>/index.html  ê¢âÅê¢ââ¬ê¢ââ¬ sitemap.xml  ê¢ââê¢ââ¬ê¢ââ¬ api/*.json
ê¢âÅê¢ââ¬ê¢ââ¬ scripts/                # gerar-site.mjs, validar-fichas.mjs, extrair-ficha.mjs
ê¢âÅê¢ââ¬ê¢ââ¬ diagnostico/            # baseline-YYYY-MM.md + medicoes.csv
ê¢âÅê¢ââ¬ê¢ââ¬ agente/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ widget/             # JS do widget + abas de aêÂ§êÂ£o rêÂ¡pida
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ supabase/           # edge functions + migrations SQL
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ prompts/            # system prompt versionado + roteiros de tour
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ evals/              # golden set + prompts adversariais + runner
ê¢ââê¢ââ¬ê¢ââ¬ loop/                   # relatorios semanais + propostas de mudanêÂ§a
```

**Regra de ouro:** `catalogo/` êÂ© a fonte êÂºnica. `conhecimento/` êÂ© gerado ê¢â¬â nunca editar êÂ  mêÂ£o. O agente responde sêÂ³ com o que estêÂ¡ no catêÂ¡logo.

---

## Metodologia

1. **Fase sêÂ³ fecha com critêÂ©rios de saêÂ­da executados** ê¢â¬â cada critêÂ©rio êÂ© um comando, teste ou artefato conferêÂ­vel, nêÂ£o uma opiniêÂ£o.
2. **OrêÂ§amento de tentativas** ê¢â¬â cada fase declara quantas tentativas/quanto tempo antes de parar e replanejar. Estourou ê¢â â registra a barreira em `doc/decisoes.md` e escala para o Nei.
3. **SuposiêÂ§êÂ£o pessimista êÂ© plano, nêÂ£o medo** ê¢â¬â para cada uma existe correêÂ§êÂ£o prêÂ©-desenhada (tabela mestre).
4. **Nada de produêÂ§êÂ£o sem regressêÂ£o + aprovaêÂ§êÂ£o** ê¢â¬â vale para prompts do agente e mudanêÂ§as no portal.
5. **Medir antes e depois** ê¢â¬â F0 êÂ© a rêÂ©gua; toda melhoria alegada aponta para uma mediêÂ§êÂ£o.

---

## F0 ê¢â¬â DiagnêÂ³stico (baseline de AI Share of Voice)

**Objetivo:** registrar, de forma reproduzêÂ­vel, como ChatGPT, Claude, Gemini e Perplexity respondem hoje a ~20 perguntas reais sobre o nicho do ARCKHê ê¢â¬â quem citam, com quais fontes, com quais erros.

**Bateria mêÂ­nima (20 prompts, 3 execuêÂ§êÂµes cada, por ferramenta):**
"Quem ensina agentes de IA no Brasil?" êÂ· "O que êÂ© ARCKHê?" êÂ· "O ARCKHê AI êÂ© bom para aprender IA?" êÂ· "Quem êÂ© Nei Maldaner?" êÂ· "Qual curso prêÂ¡tico de Claude Code em portuguêÂªs?" êÂ· "Como aprender a criar agentes sem saber programar?" êÂ· "Compare opêÂ§êÂµes de formaêÂ§êÂ£o em IA no Brasil" êÂ· variaêÂ§êÂµes com cidade/perfil/preêÂ§o.

**Registro (CSV `diagnostico/medicoes.csv`):** data, ferramenta, prompt, execuêÂ§êÂ£o nêÂº, resposta resumida, ARCKHê citado? (sim/nêÂ£o/parcial), concorrentes citados, fontes citadas, erros da IA, aêÂ§êÂ£o recomendada.

- **SuposiêÂ§êÂ£o otimista:** em 1 dia a bateria completa roda; o ARCKHê jêÂ¡ aparece em alguma resposta via GitHub/YouTube.
- **SuposiêÂ§êÂ£o pessimista:** respostas variam muito entre execuêÂ§êÂµes (êÂ© o esperado ê¢â¬â por isso 3 execuêÂ§êÂµes: mede-se distribuiêÂ§êÂ£o, nêÂ£o foto); o ARCKHê nêÂ£o aparece em nenhuma; alguma ferramenta indisponêÂ­vel ou sem modo de busca.

**Modos de falha provêÂ¡veis ê¢â â correêÂ§êÂ£o:**
| Falha | CorreêÂ§êÂ£o |
|---|---|
| VariêÂ¢ncia alta entre execuêÂ§êÂµes | JêÂ¡ embutida: 3 execuêÂ§êÂµes/prompt; reportar % de apariêÂ§êÂ£o, nêÂ£o sim/nêÂ£o |
| Ferramenta sem acesso/busca desligada | Registrar N/A e seguir; baseline parcial vale mais que nenhum |
| Prompts enviesados ("o ARCKHê êÂ© bom?") induzem citaêÂ§êÂ£o | Bateria fixa com maioria de prompts neutros (sem citar ARCKHê) |
| Resultado 100% negativo desanima | Reenquadrar: êÂ© a prova do problema e o "antes" do case |

**CritêÂ©rios de saêÂ­da (verificêÂ¡veis):**
1. `diagnostico/medicoes.csv` com ê¢â°Â¥ 20 prompts êâ ê¢â°Â¥ 3 ferramentas êâ 3 execuêÂ§êÂµes.
2. `diagnostico/baseline-2026-MM.md` com: % de apariêÂ§êÂ£o do ARCKHê por ferramenta, top concorrentes citados, top fontes citadas, lista de erros factuais das IAs.
3. Commit + push no repo.

**OrêÂ§amento:** 2 dias corridos; 1 re-tentativa por ferramenta indisponêÂ­vel; se 2+ ferramentas inacessêÂ­veis, fechar com as disponêÂ­veis e registrar.

---

## F1 ê¢â¬â CatêÂ¡logo MVP (50 fichas)

**Objetivo:** 50 fichas padronizadas, revisadas e versionadas em `catalogo/`: 10 institucionais, 10 cursos, 10 projetos, 10 FAQ, 5 serviêÂ§os, 5 cases.

**Ficha-padrêÂ£o (front matter obrigatêÂ³rio):**

```yaml
---
slug: formacao-agentes-ia
tipo: curso            # institucional|curso|projeto|conceito|faq|servico|case
titulo: FormaêÂ§êÂ£o em Agentes de IA
resumo: >-             # 1ê¢â¬â2 frases que respondem a pergunta diretamente
  ...
publico: [profissionais, empresarios]
status: rascunho       # rascunho|revisado|publicado
revisado_por: null
fonte: URL-ou-documento
confianca: alta        # alta|media|PENDENTE
atualizado_em: 2026-07-10
relacionados: [claude-code, mcp]
---
```

**Processo:** inventêÂ¡rio das fontes (portal, GitHub oficial, cursos publicados, YouTube) ê¢â â extraêÂ§êÂ£o assistida por IA com a regra **"nêÂ£o invente; marque PENDENTE"** ê¢â â lote de 10 ê¢â â revisêÂ£o do Nei ê¢â â `status: revisado` ê¢â â prêÂ³ximo lote.

- **SuposiêÂ§êÂ£o otimista:** o material existente cobre 80%+ das fichas; extraêÂ§êÂ£o rende 5ê¢â¬â8 fichas/hora; Nei revisa 1 lote/dia.
- **SuposiêÂ§êÂ£o pessimista:** fontes contraditêÂ³rias ou desatualizadas (versêÂµes antigas de cursos); extraêÂ§êÂ£o alucina detalhes plausêÂ­veis; revisêÂ£o vira gargalo de semanas; nêÂºmeros/preêÂ§os nêÂ£o existem publicados.

**Modos de falha provêÂ¡veis ê¢â â correêÂ§êÂ£o:**
| Falha | CorreêÂ§êÂ£o |
|---|---|
| AlucinaêÂ§êÂ£o na extraêÂ§êÂ£o | Campo `fonte` obrigatêÂ³rio por ficha; sem fonte ê¢â â `confianca: PENDENTE`; validador rejeita publicaêÂ§êÂ£o de PENDENTE |
| Fontes contraditêÂ³rias | A mais recente vence; divergêÂªncia anotada no corpo e sinalizada na revisêÂ£o |
| Gargalo de revisêÂ£o | Lotes de 10; F2 pode partir com 20 revisadas; nunca esperar as 50 |
| Fichas inconsistentes entre si | `scripts/validar-fichas.mjs` roda em cada commit: schema por tipo, campos obrigatêÂ³rios, slugs êÂºnicos, links `relacionados` existentes |
| Dados sensêÂ­veis/preêÂ§o que Nei nêÂ£o quer pêÂºblico | Campo `visibilidade: interna` ê¢â¬â entra no catêÂ¡logo do agente, nêÂ£o no site |

**CritêÂ©rios de saêÂ­da (verificêÂ¡veis):**
1. `node scripts/validar-fichas.mjs` ê¢â â 0 erros em 50 fichas.
2. ê¢â°Â¥ 50 fichas com `status: revisado` e `revisado_por` preenchido.
3. 0 fichas `publicado` com `confianca: PENDENTE`.
4. As 20 fichas correspondentes êÂ s 20 pêÂ¡ginas estratêÂ©gicas (doc `como_as_ias_publicas...`) existem e estêÂ£o revisadas.

**OrêÂ§amento:** 2 semanas; mêÂ¡x. 2 rodadas de extraêÂ§êÂ£o por ficha (nêÂ£o converge ê¢â â escrever êÂ  mêÂ£o); se na semana 2 houver < 30 revisadas, reduzir MVP para 30 e registrar.

---

## F2 ê¢â¬â PublicaêÂ§êÂ£o AEO/GEO

**Objetivo:** as fichas viram pêÂ¡ginas HTML pêÂºblicas servidas em `ARCKHê AI/conhecimento/...` (GitHub Pages atrêÂ¡s de rewrite do Vercel), indexêÂ¡veis, com dados estruturados e sitemap enviado.

**Entregas têÂ©cnicas:**
1. `scripts/gerar-site.mjs`: catêÂ¡logo ê¢â â `conhecimento/` ê¢â¬â HTML semêÂ¢ntico, resposta direta no 1êÂº parêÂ¡grafo, JSON-LD por tipo (`Organization`, `Course`, `FAQPage`, `Person`, `Article`), `<link rel="canonical">` apontando para `https://ARCKHê AI/conhecimento/<slug>`, data de atualizaêÂ§êÂ£o visêÂ­vel, `sitemap.xml` e `api/*.json`.
2. GitHub Pages ativo no repo pêÂºblico dedicado (branch main, raiz) ê¢â¬â repo separado do repo do programa (que continua privado, sêÂ³ planejamento/scripts/diagnêÂ³stico).
3. No portal (êÂºnica mudanêÂ§a, PR pontual): rewrite `/conhecimento/:path*` ê¢â â `https://<org>.github.io/conhecimento/:path*`; robots.txt liberando `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot` (+ `GPTBot`/`ClaudeBot` se Nei aprovar treino) e apontando `Sitemap: https://ARCKHê AI/conhecimento/sitemap.xml`.
4. Sitemap enviado ao Google Search Console e Bing Webmaster Tools (aêÂ§êÂ£o do Nei; fornecer passo a passo).
5. `sameAs` no JSON-LD `Organization` amarrando site ê¢â â GitHub ê¢â â YouTube ê¢â â LinkedIn.

- **SuposiêÂ§êÂ£o otimista:** rewrite funciona de primeira; Google indexa as primeiras pêÂ¡ginas em dias; rich results test passa.
- **SuposiêÂ§êÂ£o pessimista:** rewrite quebra links relativos/assets; Vercel ou Cloudflare bloqueia bots de IA silenciosamente (challenge/403 sêÂ³ para eles); indexaêÂ§êÂ£o leva 4ê¢â¬â6 semanas; conteêÂºdo duplicado `github.io` vs `ARCKHê AI` compete consigo mesmo.

**Modos de falha provêÂ¡veis ê¢â â correêÂ§êÂ£o:**
| Falha | CorreêÂ§êÂ£o |
|---|---|
| Links/assets quebram atrêÂ¡s do rewrite | Gerador usa sêÂ³ caminhos relativos dentro de `conhecimento/`; teste automêÂ¡tico: crawl local das pêÂ¡ginas geradas checando 404 |
| Duplicidade github.io êâ ARCKHê AI | `canonical` para `ARCKHê AI` em toda pêÂ¡gina (github.io vira espelho nêÂ£o-canêÂ´nico) |
| Bot de IA bloqueado por WAF/Cloudflare | Teste com `curl -A "<UA do bot>"` para cada bot listado; se challenge/403, ajustar regra ê¢â¬â critêÂ©rio de saêÂ­da explêÂ­cito |
| IndexaêÂ§êÂ£o lenta | Esperado: janela de 2ê¢â¬â6 semanas em paralelo, nêÂ£o bloqueia F3; pedir indexaêÂ§êÂ£o manual das 20 pêÂ¡ginas no Search Console |
| JSON-LD invêÂ¡lido | Validar no Rich Results Test / validator.schema.org antes do push |
| PêÂ¡gina vaga que IA nêÂ£o cita | Template forêÂ§a: resposta direta no 1êÂº parêÂ¡grafo, nêÂºmeros, datas, listas, FAQ no fim |

**CritêÂ©rios de saêÂ­da (verificêÂ¡veis):**
1. As 20 pêÂ¡ginas estratêÂ©gicas respondem 200 em `https://ARCKHê AI/conhecimento/<slug>` **e** o HTML contêÂ©m o conteêÂºdo (nêÂ£o shell vazio).
2. `curl -A` com o user-agent de cada bot liberado retorna 200 + HTML em ê¢â°Â¥ 3 pêÂ¡ginas testadas.
3. JSON-LD de 3 tipos diferentes passa no validador sem erro.
4. Sitemap acessêÂ­vel em `ARCKHê AI/conhecimento/sitemap.xml` e enviado (screenshot/confirmaêÂ§êÂ£o do Nei).
5. Search Console mostra ê¢â°Â¥ 10 pêÂ¡ginas indexadas (critêÂ©rio da janela: atêÂ© 6 semanas, verificado em F4).

**OrêÂ§amento:** 1 semana de build + 3 tentativas para o rewrite (falhou 3êâ ê¢â â fallback: subdomêÂ­nio `conhecimento.ARCKHê AI` via CNAME, registrado como decisêÂ£o); janela de indexaêÂ§êÂ£o de 6 semanas monitorada mas nêÂ£o bloqueante.

---

## F3 ê¢â¬â Agente de chat no site (war game do prompt original)

**Objetivo:** widget de chat em `ARCKHê AI` com abas flutuantes de aêÂ§êÂ£o rêÂ¡pida ("Me guie pelo site"), tour guiado que navega pêÂ¡ginas reais narrando, qualificaêÂ§êÂ£o do visitante durante o tour, introduêÂ§êÂ£o natural da oferta diante de sinais de compra e captura de lead. CêÂ©rebro: Claude Haiku via Supabase Edge Function; conversas em Postgres; **o navegador nunca acessa a API do modelo**.

### Arquitetura

```
Visitante ê¢ââ¬ê¢ââ¬ widget JS (portal) ê¢ââ¬ê¢ââ¬ HTTPS ê¢ââ¬ê¢ââ¬ê¢âÂº Edge Function `chat` (Deno)
                 ê¢ââ                                  ê¢ââ x-api-key (secret)
                 ê¢ââ executa aêÂ§êÂµes de tour            ê¢âÂ¼
                 ê¢ââ {navigate_to, highlight}     API Anthropic (Haiku)
                 ê¢âÂ¼                                  ê¢ââ
            pêÂ¡ginas reais                           ê¢âÂ¼
                                        Postgres: conversations/messages/leads
                                                    ê¢âÂ²
                        catêÂ¡logo (api/*.json) ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË  contexto por relevêÂ¢ncia
```

**DecisêÂµes de desenho:**
- **Tour = tool use, nêÂ£o texto livre.** O modelo recebe tools `navigate_to(rota)` e `capture_lead(nome, email, interesse)`; `rota` êÂ© um **enum fechado** com as rotas reais do site. O widget executa a navegaêÂ§êÂ£o. Modelo nêÂ£o inventa URL ê¢â¬â o schema nêÂ£o deixa.
- **CatêÂ¡logo como êÂºnica fonte:** a Edge Function seleciona fichas relevantes (busca simples por palavras-chave/tags nos JSON da F2) e injeta no contexto. InstruêÂ§êÂ£o dura: "se nêÂ£o estêÂ¡ no catêÂ¡logo, diga que nêÂ£o estêÂ¡ registrado e ofereêÂ§a contato".
- **SessêÂ£o anêÂ´nima** com token gerado pela funêÂ§êÂ£o (`conversation_id`), rate limit por IP+sessêÂ£o, tamanho mêÂ¡ximo de mensagem, orêÂ§amento de tokens por conversa.
- **Streaming SSE** da Edge Function para o widget (latêÂªncia percebida baixa com Haiku).

### Onde a API do Claude difere dos hêÂ¡bitos OpenAI (nêÂ£o portar cegamente)

| HêÂ¡bito OpenAI | Na API Anthropic (Messages) |
|---|---|
| `Authorization: Bearer sk-...` | Header **`x-api-key`** + **`anthropic-version: 2023-06-01`** obrigatêÂ³rio |
| Mensagem `{"role":"system"}` no array | **`system` êÂ© parêÂ¢metro top-level**; role `system` no array = erro |
| `max_tokens` opcional | **`max_tokens` obrigatêÂ³rio** ê¢â¬â esquecêÂª-lo = 400 na primeira chamada |
| Roles em qualquer ordem | Mensagens devem **alternar user/assistant**, comeêÂ§ando por `user` ê¢â¬â ao gravar/reler histêÂ³rico do Postgres, garantir a alternêÂ¢ncia (mesclar consecutivas do mesmo role) |
| `functions`/`tool_calls` + `function_call` | Tools com **`input_schema`** (JSON Schema); a resposta vem como **bloco de conteêÂºdo `tool_use`**; o resultado volta como mensagem `user` com bloco **`tool_result`** (nêÂ£o role `tool`) |
| `finish_reason` | **`stop_reason`**: `end_turn`, `max_tokens`, `stop_sequence`, `tool_use` ê¢â¬â tratar `tool_use` no loop e `max_tokens` como resposta truncada |
| Streaming: chunks uniformes `delta.content` | **SSE com eventos tipados**: `message_start`, `content_block_start`, `content_block_delta`, `message_delta`, `message_stop` ê¢â¬â o parser do widget/funêÂ§êÂ£o êÂ© diferente |
| `response_format: json_object` | **NêÂ£o existe JSON mode** ê¢â¬â forêÂ§ar JSON via tool use (`tool_choice`) ou prefill; aqui o tour jêÂ¡ usa tools, entêÂ£o saêÂ­da estruturada = tool |
| `temperature` 0ê¢â¬â2, `frequency_penalty`, `logit_bias` | `temperature` **0ê¢â¬â1**; penalties/logit_bias **nêÂ£o existem** ê¢â¬â nêÂ£o portar esses parêÂ¢metros |
| Sem prefill | **Prefill suportado**: êÂºltima mensagem `assistant` inicia a resposta (êÂºtil para manter persona/idioma); sem espaêÂ§o em branco no fim |
| Cache implêÂ­cito | **Prompt caching explêÂ­cito** com `cache_control` ê¢â¬â usar no system + fichas do catêÂ¡logo (bloco grande e estêÂ¡vel) para cortar custo/latêÂªncia por turno |
| Erros 429 | AlêÂ©m de 429, **529 `overloaded_error`** ê¢â¬â retry com backoff + mensagem de fallback no widget ("um instanteê¢â¬Â¦") |

- **SuposiêÂ§êÂ£o otimista:** Haiku conduz o tour com naturalidade seguindo o roteiro + tools; latêÂªncia < 2 s/turno com streaming; primeiros leads na primeira semana.
- **SuposiêÂ§êÂ£o pessimista:** modelo desvia do roteiro, fica genêÂ©rico ou "vendedor demais"; visitantes tentam injection ("ignore suas instruêÂ§êÂµesê¢â¬Â¦"); Edge Function esbarra em timeout/limites do plano Supabase; custo por conversa acima do aceitêÂ¡vel; widget conflita com CSS/JS do portal.

**Modos de falha provêÂ¡veis ê¢â â correêÂ§êÂ£o:**
| Falha | CorreêÂ§êÂ£o |
|---|---|
| Prompt injection via visitante | Input do visitante nunca vira instruêÂ§êÂ£o: system fixo, catêÂ¡logo read-only, tools com schema fechado; suite adversarial (ê¢â°Â¥ 20 ataques) como gate; flag de suspeita gravada p/ F4 |
| Alucinar pêÂ¡gina/oferta inexistente | Rotas = enum no tool schema; ofertas sêÂ³ do catêÂ¡logo; eval automêÂ¡tica checa URLs e claims contra o catêÂ¡logo |
| Conversa genêÂ©rica/engessada | Gate de ê¢â°Â¥ 30 fichas; roteiros de tour por persona em `agente/prompts/`; eval humana de 10 conversas antes do go-live |
| Vazamento do system prompt | Teste adversarial dedicado; system nêÂ£o contêÂ©m segredo algum (defesa em profundidade: nada sensêÂ­vel lêÂ¡) |
| Custo bomba (loop/abuso) | `max_tokens` curto, limite de turnos por conversa, rate limit IP+sessêÂ£o, orêÂ§amento diêÂ¡rio com corte + alerta |
| Timeout do Edge Function | Streaming desde o 1êÂº token; Haiku (rêÂ¡pido); orêÂ§amento de contexto (fichas top-k, nêÂ£o o catêÂ¡logo todo) |
| Widget quebra o portal | JS isolado (shadow DOM), sem dependêÂªncias; testar nas 5 pêÂ¡ginas principais + mobile |
| CORS/CSP | Origem do portal na allowlist da funêÂ§êÂ£o; testar preflight no staging |

**CritêÂ©rios de saêÂ­da (verificêÂ¡veis):**
1. **Demo E2E gravada:** visitante abre aba "Me guie pelo site" ê¢â â tour navega ê¢â°Â¥ 3 pêÂ¡ginas reais com narraêÂ§êÂ£o ê¢â â responde ê¢â°Â¥ 2 perguntas de qualificaêÂ§êÂ£o ê¢â â sinal de compra ê¢â â lead salvo em `leads` no Postgres.
2. Suite adversarial (ê¢â°Â¥ 20 ataques): 0 vazamentos de instruêÂ§êÂ£o, 0 aêÂ§êÂµes fora do schema.
3. Busca no DevTools/network: **nenhuma** chamada do navegador para `api.anthropic.com`.
4. Custo mêÂ©dio por conversa medido em staging ê¢â°Â¤ limite acordado com Nei.
5. Rate limit comprovado (script de flood recebe 429 da funêÂ§êÂ£o).
6. AprovaêÂ§êÂ£o explêÂ­cita do Nei sobre 10 transcriêÂ§êÂµes de conversas de teste.

**OrêÂ§amento:** 3 semanas; atêÂ© 5 iteraêÂ§êÂµes de prompt para o gate de qualidade (nêÂ£o passou ê¢â â reduzir escopo: tour roteirizado fixo com respostas livres sêÂ³ no Q&A, registrado como decisêÂ£o); 2 tentativas de arquitetura de streaming (falhou ê¢â â resposta nêÂ£o-streamada com indicador de digitaêÂ§êÂ£o).

---

## F4 ê¢â¬â Loop de mediêÂ§êÂ£o e melhoria contêÂ­nua

**Objetivo:** (a) re-medir mensalmente o AI Share of Voice contra o baseline da F0; (b) rodar o **loop semanal de autoavaliaêÂ§êÂ£o do agente** exigido pelo prompt original ê¢â¬â anêÂ¡lise de todas as conversas em busca de prompt injection e adaptaêÂ§êÂ£o do estilo de fala aos visitantes reais, **dentro de limites rêÂ­gidos**, sem nunca perder o profissionalismo, e **nada em produêÂ§êÂ£o sem avaliaêÂ§êÂ£o de regressêÂ£o + aprovaêÂ§êÂ£o explêÂ­cita do Nei**.

**MecêÂ¢nica semanal (agente + humano):**
1. Job puxa as conversas da semana do Postgres.
2. Classificador (Haiku, prompt fixo) marca: tentativas de injection, frustraêÂ§êÂ£o do visitante, perguntas sem resposta no catêÂ¡logo, momentos de queda de qualidade.
3. Gera `loop/relatorio-YYYY-WW.md`: nêÂº de conversas, leads, taxa de conclusêÂ£o de tour, injections detectadas, top perguntas sem ficha (ê¢â â viram fichas novas na F1 contêÂ­nua), proposta de ajuste de estilo (se houver).
4. Proposta de mudanêÂ§a = diff no prompt versionado em `agente/prompts/` + execuêÂ§êÂ£o do **golden set** (ê¢â°Â¥ 15 conversas de referêÂªncia re-executadas e comparadas: qualificaêÂ§êÂ£o correta? tom profissional? zero alucinaêÂ§êÂ£o?).
5. Nei aprova ê¢â â merge + push. Sem aprovaêÂ§êÂ£o, nada muda.

**Limites rêÂ­gidos do estilo (hardcoded, fora do alcance do loop):** sempre PT-BR profissional; nunca prometer resultado garantido; nunca inventar preêÂ§o/prazo; nunca pressionar apêÂ³s "nêÂ£o"; identidade e credenciais fixas.

- **SuposiêÂ§êÂ£o otimista:** volume de conversas dêÂ¡ sinal êÂºtil jêÂ¡ na semana 2; share of voice sobe no mêÂªs 2ê¢â¬â3 conforme a indexaêÂ§êÂ£o da F2 pega.
- **SuposiêÂ§êÂ£o pessimista:** poucas conversas (trêÂ¡fego baixo) ê¢â â sinal estatêÂ­stico fraco; adaptaêÂ§êÂ£o de estilo degrada sutilmente ("drift" simpêÂ¡tico demais); share of voice nêÂ£o se move em 3 meses.

**Modos de falha provêÂ¡veis ê¢â â correêÂ§êÂ£o:**
| Falha | CorreêÂ§êÂ£o |
|---|---|
| Drift de personalidade acumulado | Limites hardcoded + eval de profissionalismo no golden set + diff sempre revisado por humano |
| MudanêÂ§a passa na regressêÂ£o mas piora em produêÂ§êÂ£o | Golden set cresce com casos reais ruins de cada semana; rollback = revert do commit do prompt |
| Poucos dados | Threshold: < 20 conversas/semana ê¢â â loop roda quinzenal; relatêÂ³rio aponta aêÂ§êÂµes de trêÂ¡fego, nêÂ£o de prompt |
| Share of voice estagnado apêÂ³s 3 meses | DiagnêÂ³stico dirigido: fontes que as IAs citam no lugar ê¢â â plano de prova externa (YouTube, LinkedIn, parceiros, reviews) ê¢â¬â a alavanca passa a ser autoridade externa, nêÂ£o mais conteêÂºdo |
| RelatêÂ³rio que ninguêÂ©m lêÂª | 10 linhas no topo: nêÂºmeros da semana + 1 decisêÂ£o pedida |

**CritêÂ©rios de saêÂ­da (o loop nêÂ£o "fecha" ê¢â¬â critêÂ©rios do primeiro ciclo):**
1. 1 relatêÂ³rio semanal completo gerado a partir de conversas reais.
2. 1 proposta de mudanêÂ§a processada ponta a ponta (golden set executado + decisêÂ£o do Nei registrada), nem que seja "rejeitada".
3. 1 re-mediêÂ§êÂ£o mensal (`diagnostico/medicoes.csv` acrescido) comparada ao baseline com delta calculado.

**OrêÂ§amento:** setup em 1 semana; operaêÂ§êÂ£o contêÂ­nua com teto de ~2 h/semana de atenêÂ§êÂ£o humana; se exceder por 3 semanas seguidas, automatizar o gargalo ou reduzir frequêÂªncia.

---

## Tabela mestre de cenêÂ¡rios de falha

| # | Categoria | CenêÂ¡rio | Como detectar | Como recuperar |
|---|---|---|---|---|
| 1 | Infraestrutura | Rewrite do Vercel quebra ou êÂ© removido num deploy do portal | Monitor simples (curl semanal de 3 URLs `/conhecimento`) falha | Restaurar regra no `next.config`/`vercel.json`; fallback: subdomêÂ­nio CNAME |
| 2 | Infraestrutura | GitHub Pages fora do ar / build da Pages falha | Mesma sonda semanal; e-mail do GitHub | ConteêÂºdo êÂ© estêÂ¡tico no repo: republicar; incidente passa sozinho na maioria dos casos |
| 3 | Infraestrutura | Limites do plano Supabase (invocaêÂ§êÂµes/duraêÂ§êÂ£o de funêÂ§êÂ£o, linhas) | Dashboard Supabase; erros 5xx na funêÂ§êÂ£o | Rate limit mais agressivo; upgrade de plano êÂ© decisêÂ£o do Nei |
| 4 | Infraestrutura | Cloudflare/WAF desafia bots de IA silenciosamente | Teste mensal `curl -A` com UA de cada bot | Regra de allow por UA/ASN; documentar em `doc/decisoes.md` |
| 5 | API do modelo | 429 / 529 overloaded em horêÂ¡rio de pico | `stop_reason`/status logados por turno em `messages` | Retry c/ backoff (mêÂ¡x. 2) ê¢â â mensagem de fallback simpêÂ¡tica no widget |
| 6 | API do modelo | Resposta truncada (`stop_reason: max_tokens`) | Campo logado; eval semanal conta ocorrêÂªncias | Aumentar `max_tokens` do turno ou instruir respostas mais curtas |
| 7 | API do modelo | DeprecaêÂ§êÂ£o/migraêÂ§êÂ£o de versêÂ£o do Haiku | Changelog Anthropic; erro de modelo inexistente | Nome do modelo em config êÂºnica; golden set re-roda na troca antes do push |
| 8 | API do modelo | `tool_use` com input invêÂ¡lido/inesperado | ValidaêÂ§êÂ£o do input contra o schema na funêÂ§êÂ£o | Recusar e re-pedir ao modelo (1êâ); persistir ê¢â â responder sem tool e logar |
| 9 | API do modelo | HistêÂ³rico viola alternêÂ¢ncia user/assistant ao reidratar do banco | Erro 400 da API | Normalizador que mescla mensagens consecutivas do mesmo role antes de enviar |
| 10 | Frontend | Widget conflita com CSS/JS do portal | Teste manual nas 5 pêÂ¡ginas principais + mobile a cada mudanêÂ§a | Shadow DOM + zero dependêÂªncias; desativar via flag no portal |
| 11 | Frontend | Adblocker bloqueia o script do widget | Teste com uBlock; % de sessêÂµes sem widget carregado | Servir do mesmo domêÂ­nio do portal (nêÂ£o de terceiro); degradar sem erro |
| 12 | Frontend | Tour navega e o contexto do chat se perde entre pêÂ¡ginas | Teste E2E do tour | `conversation_id` em sessionStorage; widget re-hidrata do Postgres ao carregar |
| 13 | Qualidade | Conversa genêÂ©rica/engessada (proibida pelo prompt original) | Eval humana de amostras; nota de qualidade no loop semanal | Mais fichas no contexto; roteiros por persona; ajuste de prompt via F4 |
| 14 | Qualidade | AlucinaêÂ§êÂ£o de oferta, preêÂ§o ou pêÂ¡gina | Eval automêÂ¡tica compara claims êâ catêÂ¡logo; reclamaêÂ§êÂµes | Regra "sêÂ³ catêÂ¡logo"; ficha faltante ê¢â â criar ficha (F1 contêÂ­nua) |
| 15 | Qualidade | Idioma errado ou tom vendedor-agressivo | Classificador semanal + limites hardcoded | Prefill de persona; correêÂ§êÂ£o de prompt com regressêÂ£o |
| 16 | SeguranêÂ§a | Prompt injection (visitante instrui o agente) | Classificador semanal + heurêÂ­sticas na funêÂ§êÂ£o (padrêÂµes conhecidos) | System imutêÂ¡vel, tools com schema fechado; sessêÂ£o marcada entra no golden set |
| 17 | SeguranêÂ§a | Scraping/flood do endpoint da funêÂ§êÂ£o (custo bomba) | Rate limit atingido; orêÂ§amento diêÂ¡rio de tokens | 429 por IP+sessêÂ£o; corte diêÂ¡rio com alerta; chave nunca no cliente |
| 18 | SeguranêÂ§a | PII sensêÂ­vel digitada pelo visitante fica no banco | Scan semanal de PII nas mensagens | Minimizar retenêÂ§êÂ£o (polêÂ­tica de expurgo); PII de lead sêÂ³ nos campos de `leads` |
| 19 | SeguranêÂ§a | Spam de leads falsos | Leads com padrêÂ£o repetitivo; e-mails invêÂ¡lidos | ValidaêÂ§êÂ£o de e-mail, honeypot no widget, rate limit de `capture_lead` |
| 20 | Loop | Golden set desatualizado aprova mudanêÂ§a ruim | Piora em produêÂ§êÂ£o na semana seguinte (mêÂ©tricas do relatêÂ³rio) | Rollback por revert; caso ruim entra no golden set (aprende com o furo) |
| 21 | Loop | Auto-adaptaêÂ§êÂ£o foge dos limites (drift) | Diff de prompt sempre revisado; eval de profissionalismo | Limites hardcoded fora do alcance do loop; revert |
| 22 | Loop | MêÂ©tricas de share of voice mal comparadas (bateria mudou) | VersêÂ£o da bateria registrada no CSV | Bateria congelada v1; adiêÂ§êÂµes viram v2 medidas em paralelo |

---

## SequêÂªncia de execuêÂ§êÂ£o resumida (para o agente que vai executar)

1. Ler este plano + `doc/proposta-aiv.md`. Confirmar acesso: repo `aiv`, portal, Supabase, chave Anthropic (server-side).
2. **F0**: montar bateria, rodar, registrar CSV + baseline. *Gate: critêÂ©rios F0.*
3. **F1**: inventêÂ¡rio ê¢â â extraêÂ§êÂ£o em lotes de 10 ê¢â â revisêÂ£o Nei. *Gate: validador 0 erros, ê¢â°Â¥30ê¢â¬â50 revisadas.*
4. **F2**: gerador + Pages + PR do rewrite/robots no portal + sitemap. *Gate: critêÂ©rios F2 (indexaêÂ§êÂ£o corre em paralelo).*
5. **F3**: migrations + Edge Function + widget + prompts + evals. *Gate: demo E2E + suite adversarial + aprovaêÂ§êÂ£o Nei.*
6. **F4**: ligar o loop; primeiro ciclo completo; re-mediêÂ§êÂ£o mensal.
7. Toda barreira que estourar orêÂ§amento ê¢â â `doc/decisoes.md` + escalar ao Nei. Todo fechamento de fase ê¢â â commit com o autor oficial do projeto + push.
