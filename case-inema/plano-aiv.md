# Plano AIV â€” AI Visibility do ARCKHÉ (War Game F0â€“F4)

*VersÃ£o 1.0 Â· 2026-07-10 Â· Escrito para um agente comeÃ§ando do zero, sem contexto anterior.*

---

## PreÃ¢mbulo

### O que Ã© este projeto

O **AIV** (AI Visibility) Ã© o programa que torna o **ARCKHÉ** â€” plataforma brasileira de formaÃ§Ã£o prÃ¡tica em IA, agentes e automaÃ§Ã£o, criada por Nei Maldaner â€” **encontrÃ¡vel, citÃ¡vel e recomendÃ¡vel por sistemas de IA** (ChatGPT, Claude, Gemini, Perplexity, Google AI Overviews), e que instala no site um **agente de chat comercial** que guia visitantes, qualifica interesse e captura leads.

O ARCKHÉ Ã© o cliente-zero. O resultado documentado vira case e depois produto vendÃ¡vel ("CatÃ¡logo de Conhecimento para IA" / auditoria AEO-GEO) para outras empresas.

### Contexto que vocÃª (agente executor) precisa saber

- **Portal ARCKHÉ** = `ARCKHÉ AI`, projeto Next.js no Vercel (repo prÃ³prio do portal).
- **Este repo** = o repo privado do programa AIV. Todo o conteÃºdo do AIV vive aqui.
- **Publicar = commit + push.** O deploy Ã© automÃ¡tico (webhook git â†’ Vercel / GitHub Pages). **Nunca** interagir com o dashboard do Vercel, nem re-disparar deploys, nem monitorar status de deploy. Tarefa termina no push.
- **Autor de todo commit:** a conta oficial do projeto (author E committer).
- **Documentos-fonte** em `doc/`: tese de mercado (`catalogo_conhecimento_ia.md`), estrutura dos catÃ¡logos (`catalogos_conhecimento_ARCKHÉ.md`), visibilidade externa (`como_as_ias_publicas_conhecem_o_ARCKHÉ.md`), prompt original do war game (`prompt-war-game-portugues.md`), proposta aprovada (`proposta-aiv.md`).
- **AprovaÃ§Ãµes:** mudanÃ§as de comportamento do agente de chat em produÃ§Ã£o exigem aprovaÃ§Ã£o explÃ­cita do Nei. MudanÃ§as no portal (rewrite, robots) sÃ£o pontuais e tambÃ©m passam por ele.

### Por que war game

Este plano **assume que barreiras vÃ£o aparecer**: indexaÃ§Ã£o que nÃ£o acontece, rewrite que quebra, modelo que alucina, injection, custo estourando. Cada fase declara suposiÃ§Ã£o otimista E pessimista, modos de falha com correÃ§Ã£o, critÃ©rios de saÃ­da **verificÃ¡veis** (nada fecha "no olho") e orÃ§amento de tentativas (quando parar de insistir e replanejar). Nenhuma fase Ã© dada como pronta sem o teste correspondente executado e o resultado real registrado.

---

## Caminho crÃ­tico

```
F0 DiagnÃ³stico â”€â”€â–º F1 CatÃ¡logo (50 fichas) â”€â”€â–º F2 PublicaÃ§Ã£o â”€â”€â–º F3 Agente â”€â”€â–º F4 Loop
   (2 dias)           (1â€“2 semanas)              (1 semana build      (2â€“3        (contÃ­nuo)
                                                  + 2â€“6 sem. de       semanas)
                                                  indexaÃ§Ã£o em
                                                  paralelo)
```

DependÃªncias reais (o resto pode sobrepor):

1. **F0 antes de tudo** â€” sem baseline, nenhum resultado posterior Ã© mensurÃ¡vel.
2. **F1 â†’ F2**: as pÃ¡ginas pÃºblicas sÃ£o geradas das fichas. F2 pode comeÃ§ar com as primeiras 20 fichas prontas; nÃ£o precisa das 50.
3. **F1 â†’ F3**: o agente responde a partir do catÃ¡logo. F3 pode iniciar o esqueleto tÃ©cnico (Edge Function, tabelas, widget) em paralelo Ã  F1, mas o **gate de qualidade de conversa** exige â‰¥30 fichas revisadas.
4. **A janela de indexaÃ§Ã£o da F2 (2â€“6 semanas) NÃƒO bloqueia F3** â€” corre em paralelo.
5. **F4 sÃ³ liga depois de F3 em produÃ§Ã£o** (loop do agente) e de F2 publicada (re-mediÃ§Ã£o de share of voice).

O caminho crÃ­tico de esforÃ§o humano Ã© **F1 (revisÃ£o das fichas)** â€” todo o resto Ã© automatizÃ¡vel; a revisÃ£o do Nei nÃ£o Ã©. MitigaÃ§Ã£o: lotes de 10 fichas.

---

## Stack

| Camada | Escolha | Por quÃª |
|---|---|---|
| Fonte de conteÃºdo | Markdown + front matter YAML no repo `aiv/catalogo/` | VersionÃ¡vel, legÃ­vel por humano e mÃ¡quina, Ã© o formato dos docs-fonte |
| ValidaÃ§Ã£o de fichas | Script Node (`scripts/validar-fichas.mjs`) com schema por tipo de ficha | CritÃ©rio de saÃ­da verificÃ¡vel da F1 |
| Site pÃºblico | HTML estÃ¡tico gerado por script Node (`scripts/gerar-site.mjs`) â†’ pasta `conhecimento/` â†’ GitHub Pages | Self-contained, zero dependÃªncia de build externo, publica por push |
| ExposiÃ§Ã£o no domÃ­nio | **Rewrite no Vercel**: `ARCKHÉ AI/conhecimento/:path*` â†’ `<org>.github.io/conhecimento/:path*` (repo pÃºblico dedicado, separado do repo do programa que Ã© privado) | Autoridade AEO acumula em `ARCKHÉ AI`; conteÃºdo atualiza sem tocar no portal |
| API de conteÃºdo | JSON estÃ¡tico gerado junto com o site (`conhecimento/api/*.json`) | "API" sem servidor: o agente e terceiros consomem os mesmos arquivos |
| CÃ©rebro do agente | **Claude Haiku** (`claude-haiku-4-5-20251001`) via API Anthropic | Definido no prompt original; custo/latÃªncia adequados a chat de site |
| Backend do agente | **Supabase Edge Functions** (Deno) â€” o navegador **nunca** chama a API do modelo | Definido no prompt original; chave da API fica no servidor |
| PersistÃªncia | **Supabase Postgres**: `conversations`, `messages`, `leads`, `eval_runs` | Definido no prompt original; alimenta o loop da F4 |
| Widget | Vanilla JS embarcado no portal (1 `<script>`) | Sem framework, sem conflito com o Next.js do portal |
| DiagnÃ³stico/mediÃ§Ã£o | Planilha CSV + relatÃ³rios MD em `diagnostico/` | ComeÃ§a manual; automaÃ§Ã£o sÃ³ depois que o processo estabilizar |

## Estrutura do repositÃ³rio

```
aiv/
â”œâ”€â”€ doc/                    # documentos-fonte, proposta, este plano
â”œâ”€â”€ catalogo/               # FONTE ÃšNICA â€” fichas MD+YAML
â”‚   â”œâ”€â”€ institucional/  â”œâ”€â”€ cursos/  â”œâ”€â”€ projetos/
â”‚   â”œâ”€â”€ conceitos/      â”œâ”€â”€ faq/     â”œâ”€â”€ servicos/  â””â”€â”€ cases/
â”œâ”€â”€ conhecimento/           # SAÃDA gerada â€” HTML pÃºblico (GitHub Pages)
â”‚   â”œâ”€â”€ index.html  â”œâ”€â”€ <slug>/index.html  â”œâ”€â”€ sitemap.xml  â””â”€â”€ api/*.json
â”œâ”€â”€ scripts/                # gerar-site.mjs, validar-fichas.mjs, extrair-ficha.mjs
â”œâ”€â”€ diagnostico/            # baseline-YYYY-MM.md + medicoes.csv
â”œâ”€â”€ agente/
â”‚   â”œâ”€â”€ widget/             # JS do widget + abas de aÃ§Ã£o rÃ¡pida
â”‚   â”œâ”€â”€ supabase/           # edge functions + migrations SQL
â”‚   â”œâ”€â”€ prompts/            # system prompt versionado + roteiros de tour
â”‚   â””â”€â”€ evals/              # golden set + prompts adversariais + runner
â””â”€â”€ loop/                   # relatorios semanais + propostas de mudanÃ§a
```

**Regra de ouro:** `catalogo/` Ã© a fonte Ãºnica. `conhecimento/` Ã© gerado â€” nunca editar Ã  mÃ£o. O agente responde sÃ³ com o que estÃ¡ no catÃ¡logo.

---

## Metodologia

1. **Fase sÃ³ fecha com critÃ©rios de saÃ­da executados** â€” cada critÃ©rio Ã© um comando, teste ou artefato conferÃ­vel, nÃ£o uma opiniÃ£o.
2. **OrÃ§amento de tentativas** â€” cada fase declara quantas tentativas/quanto tempo antes de parar e replanejar. Estourou â†’ registra a barreira em `doc/decisoes.md` e escala para o Nei.
3. **SuposiÃ§Ã£o pessimista Ã© plano, nÃ£o medo** â€” para cada uma existe correÃ§Ã£o prÃ©-desenhada (tabela mestre).
4. **Nada de produÃ§Ã£o sem regressÃ£o + aprovaÃ§Ã£o** â€” vale para prompts do agente e mudanÃ§as no portal.
5. **Medir antes e depois** â€” F0 Ã© a rÃ©gua; toda melhoria alegada aponta para uma mediÃ§Ã£o.

---

## F0 â€” DiagnÃ³stico (baseline de AI Share of Voice)

**Objetivo:** registrar, de forma reproduzÃ­vel, como ChatGPT, Claude, Gemini e Perplexity respondem hoje a ~20 perguntas reais sobre o nicho do ARCKHÉ â€” quem citam, com quais fontes, com quais erros.

**Bateria mÃ­nima (20 prompts, 3 execuÃ§Ãµes cada, por ferramenta):**
"Quem ensina agentes de IA no Brasil?" Â· "O que Ã© ARCKHÉ?" Â· "O ARCKHÉ AI Ã© bom para aprender IA?" Â· "Quem Ã© Nei Maldaner?" Â· "Qual curso prÃ¡tico de Claude Code em portuguÃªs?" Â· "Como aprender a criar agentes sem saber programar?" Â· "Compare opÃ§Ãµes de formaÃ§Ã£o em IA no Brasil" Â· variaÃ§Ãµes com cidade/perfil/preÃ§o.

**Registro (CSV `diagnostico/medicoes.csv`):** data, ferramenta, prompt, execuÃ§Ã£o nÂº, resposta resumida, ARCKHÉ citado? (sim/nÃ£o/parcial), concorrentes citados, fontes citadas, erros da IA, aÃ§Ã£o recomendada.

- **SuposiÃ§Ã£o otimista:** em 1 dia a bateria completa roda; o ARCKHÉ jÃ¡ aparece em alguma resposta via GitHub/YouTube.
- **SuposiÃ§Ã£o pessimista:** respostas variam muito entre execuÃ§Ãµes (Ã© o esperado â€” por isso 3 execuÃ§Ãµes: mede-se distribuiÃ§Ã£o, nÃ£o foto); o ARCKHÉ nÃ£o aparece em nenhuma; alguma ferramenta indisponÃ­vel ou sem modo de busca.

**Modos de falha provÃ¡veis â†’ correÃ§Ã£o:**
| Falha | CorreÃ§Ã£o |
|---|---|
| VariÃ¢ncia alta entre execuÃ§Ãµes | JÃ¡ embutida: 3 execuÃ§Ãµes/prompt; reportar % de apariÃ§Ã£o, nÃ£o sim/nÃ£o |
| Ferramenta sem acesso/busca desligada | Registrar N/A e seguir; baseline parcial vale mais que nenhum |
| Prompts enviesados ("o ARCKHÉ Ã© bom?") induzem citaÃ§Ã£o | Bateria fixa com maioria de prompts neutros (sem citar ARCKHÉ) |
| Resultado 100% negativo desanima | Reenquadrar: Ã© a prova do problema e o "antes" do case |

**CritÃ©rios de saÃ­da (verificÃ¡veis):**
1. `diagnostico/medicoes.csv` com â‰¥ 20 prompts Ã— â‰¥ 3 ferramentas Ã— 3 execuÃ§Ãµes.
2. `diagnostico/baseline-2026-MM.md` com: % de apariÃ§Ã£o do ARCKHÉ por ferramenta, top concorrentes citados, top fontes citadas, lista de erros factuais das IAs.
3. Commit + push no repo.

**OrÃ§amento:** 2 dias corridos; 1 re-tentativa por ferramenta indisponÃ­vel; se 2+ ferramentas inacessÃ­veis, fechar com as disponÃ­veis e registrar.

---

## F1 â€” CatÃ¡logo MVP (50 fichas)

**Objetivo:** 50 fichas padronizadas, revisadas e versionadas em `catalogo/`: 10 institucionais, 10 cursos, 10 projetos, 10 FAQ, 5 serviÃ§os, 5 cases.

**Ficha-padrÃ£o (front matter obrigatÃ³rio):**

```yaml
---
slug: formacao-agentes-ia
tipo: curso            # institucional|curso|projeto|conceito|faq|servico|case
titulo: FormaÃ§Ã£o em Agentes de IA
resumo: >-             # 1â€“2 frases que respondem a pergunta diretamente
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

**Processo:** inventÃ¡rio das fontes (portal, GitHub oficial, cursos publicados, YouTube) â†’ extraÃ§Ã£o assistida por IA com a regra **"nÃ£o invente; marque PENDENTE"** â†’ lote de 10 â†’ revisÃ£o do Nei â†’ `status: revisado` â†’ prÃ³ximo lote.

- **SuposiÃ§Ã£o otimista:** o material existente cobre 80%+ das fichas; extraÃ§Ã£o rende 5â€“8 fichas/hora; Nei revisa 1 lote/dia.
- **SuposiÃ§Ã£o pessimista:** fontes contraditÃ³rias ou desatualizadas (versÃµes antigas de cursos); extraÃ§Ã£o alucina detalhes plausÃ­veis; revisÃ£o vira gargalo de semanas; nÃºmeros/preÃ§os nÃ£o existem publicados.

**Modos de falha provÃ¡veis â†’ correÃ§Ã£o:**
| Falha | CorreÃ§Ã£o |
|---|---|
| AlucinaÃ§Ã£o na extraÃ§Ã£o | Campo `fonte` obrigatÃ³rio por ficha; sem fonte â†’ `confianca: PENDENTE`; validador rejeita publicaÃ§Ã£o de PENDENTE |
| Fontes contraditÃ³rias | A mais recente vence; divergÃªncia anotada no corpo e sinalizada na revisÃ£o |
| Gargalo de revisÃ£o | Lotes de 10; F2 pode partir com 20 revisadas; nunca esperar as 50 |
| Fichas inconsistentes entre si | `scripts/validar-fichas.mjs` roda em cada commit: schema por tipo, campos obrigatÃ³rios, slugs Ãºnicos, links `relacionados` existentes |
| Dados sensÃ­veis/preÃ§o que Nei nÃ£o quer pÃºblico | Campo `visibilidade: interna` â€” entra no catÃ¡logo do agente, nÃ£o no site |

**CritÃ©rios de saÃ­da (verificÃ¡veis):**
1. `node scripts/validar-fichas.mjs` â†’ 0 erros em 50 fichas.
2. â‰¥ 50 fichas com `status: revisado` e `revisado_por` preenchido.
3. 0 fichas `publicado` com `confianca: PENDENTE`.
4. As 20 fichas correspondentes Ã s 20 pÃ¡ginas estratÃ©gicas (doc `como_as_ias_publicas...`) existem e estÃ£o revisadas.

**OrÃ§amento:** 2 semanas; mÃ¡x. 2 rodadas de extraÃ§Ã£o por ficha (nÃ£o converge â†’ escrever Ã  mÃ£o); se na semana 2 houver < 30 revisadas, reduzir MVP para 30 e registrar.

---

## F2 â€” PublicaÃ§Ã£o AEO/GEO

**Objetivo:** as fichas viram pÃ¡ginas HTML pÃºblicas servidas em `ARCKHÉ AI/conhecimento/...` (GitHub Pages atrÃ¡s de rewrite do Vercel), indexÃ¡veis, com dados estruturados e sitemap enviado.

**Entregas tÃ©cnicas:**
1. `scripts/gerar-site.mjs`: catÃ¡logo â†’ `conhecimento/` â€” HTML semÃ¢ntico, resposta direta no 1Âº parÃ¡grafo, JSON-LD por tipo (`Organization`, `Course`, `FAQPage`, `Person`, `Article`), `<link rel="canonical">` apontando para `https://ARCKHÉ AI/conhecimento/<slug>`, data de atualizaÃ§Ã£o visÃ­vel, `sitemap.xml` e `api/*.json`.
2. GitHub Pages ativo no repo pÃºblico dedicado (branch main, raiz) â€” repo separado do repo do programa (que continua privado, sÃ³ planejamento/scripts/diagnÃ³stico).
3. No portal (Ãºnica mudanÃ§a, PR pontual): rewrite `/conhecimento/:path*` â†’ `https://<org>.github.io/conhecimento/:path*`; robots.txt liberando `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot` (+ `GPTBot`/`ClaudeBot` se Nei aprovar treino) e apontando `Sitemap: https://ARCKHÉ AI/conhecimento/sitemap.xml`.
4. Sitemap enviado ao Google Search Console e Bing Webmaster Tools (aÃ§Ã£o do Nei; fornecer passo a passo).
5. `sameAs` no JSON-LD `Organization` amarrando site â†” GitHub â†” YouTube â†” LinkedIn.

- **SuposiÃ§Ã£o otimista:** rewrite funciona de primeira; Google indexa as primeiras pÃ¡ginas em dias; rich results test passa.
- **SuposiÃ§Ã£o pessimista:** rewrite quebra links relativos/assets; Vercel ou Cloudflare bloqueia bots de IA silenciosamente (challenge/403 sÃ³ para eles); indexaÃ§Ã£o leva 4â€“6 semanas; conteÃºdo duplicado `github.io` vs `ARCKHÉ AI` compete consigo mesmo.

**Modos de falha provÃ¡veis â†’ correÃ§Ã£o:**
| Falha | CorreÃ§Ã£o |
|---|---|
| Links/assets quebram atrÃ¡s do rewrite | Gerador usa sÃ³ caminhos relativos dentro de `conhecimento/`; teste automÃ¡tico: crawl local das pÃ¡ginas geradas checando 404 |
| Duplicidade github.io Ã— ARCKHÉ AI | `canonical` para `ARCKHÉ AI` em toda pÃ¡gina (github.io vira espelho nÃ£o-canÃ´nico) |
| Bot de IA bloqueado por WAF/Cloudflare | Teste com `curl -A "<UA do bot>"` para cada bot listado; se challenge/403, ajustar regra â€” critÃ©rio de saÃ­da explÃ­cito |
| IndexaÃ§Ã£o lenta | Esperado: janela de 2â€“6 semanas em paralelo, nÃ£o bloqueia F3; pedir indexaÃ§Ã£o manual das 20 pÃ¡ginas no Search Console |
| JSON-LD invÃ¡lido | Validar no Rich Results Test / validator.schema.org antes do push |
| PÃ¡gina vaga que IA nÃ£o cita | Template forÃ§a: resposta direta no 1Âº parÃ¡grafo, nÃºmeros, datas, listas, FAQ no fim |

**CritÃ©rios de saÃ­da (verificÃ¡veis):**
1. As 20 pÃ¡ginas estratÃ©gicas respondem 200 em `https://ARCKHÉ AI/conhecimento/<slug>` **e** o HTML contÃ©m o conteÃºdo (nÃ£o shell vazio).
2. `curl -A` com o user-agent de cada bot liberado retorna 200 + HTML em â‰¥ 3 pÃ¡ginas testadas.
3. JSON-LD de 3 tipos diferentes passa no validador sem erro.
4. Sitemap acessÃ­vel em `ARCKHÉ AI/conhecimento/sitemap.xml` e enviado (screenshot/confirmaÃ§Ã£o do Nei).
5. Search Console mostra â‰¥ 10 pÃ¡ginas indexadas (critÃ©rio da janela: atÃ© 6 semanas, verificado em F4).

**OrÃ§amento:** 1 semana de build + 3 tentativas para o rewrite (falhou 3Ã— â†’ fallback: subdomÃ­nio `conhecimento.ARCKHÉ AI` via CNAME, registrado como decisÃ£o); janela de indexaÃ§Ã£o de 6 semanas monitorada mas nÃ£o bloqueante.

---

## F3 â€” Agente de chat no site (war game do prompt original)

**Objetivo:** widget de chat em `ARCKHÉ AI` com abas flutuantes de aÃ§Ã£o rÃ¡pida ("Me guie pelo site"), tour guiado que navega pÃ¡ginas reais narrando, qualificaÃ§Ã£o do visitante durante o tour, introduÃ§Ã£o natural da oferta diante de sinais de compra e captura de lead. CÃ©rebro: Claude Haiku via Supabase Edge Function; conversas em Postgres; **o navegador nunca acessa a API do modelo**.

### Arquitetura

```
Visitante â”€â”€ widget JS (portal) â”€â”€ HTTPS â”€â”€â–º Edge Function `chat` (Deno)
                 â”‚                                  â”‚ x-api-key (secret)
                 â”‚ executa aÃ§Ãµes de tour            â–¼
                 â”‚ {navigate_to, highlight}     API Anthropic (Haiku)
                 â–¼                                  â”‚
            pÃ¡ginas reais                           â–¼
                                        Postgres: conversations/messages/leads
                                                    â–²
                        catÃ¡logo (api/*.json) â”€â”€â”€â”€â”€â”€â”˜  contexto por relevÃ¢ncia
```

**DecisÃµes de desenho:**
- **Tour = tool use, nÃ£o texto livre.** O modelo recebe tools `navigate_to(rota)` e `capture_lead(nome, email, interesse)`; `rota` Ã© um **enum fechado** com as rotas reais do site. O widget executa a navegaÃ§Ã£o. Modelo nÃ£o inventa URL â€” o schema nÃ£o deixa.
- **CatÃ¡logo como Ãºnica fonte:** a Edge Function seleciona fichas relevantes (busca simples por palavras-chave/tags nos JSON da F2) e injeta no contexto. InstruÃ§Ã£o dura: "se nÃ£o estÃ¡ no catÃ¡logo, diga que nÃ£o estÃ¡ registrado e ofereÃ§a contato".
- **SessÃ£o anÃ´nima** com token gerado pela funÃ§Ã£o (`conversation_id`), rate limit por IP+sessÃ£o, tamanho mÃ¡ximo de mensagem, orÃ§amento de tokens por conversa.
- **Streaming SSE** da Edge Function para o widget (latÃªncia percebida baixa com Haiku).

### Onde a API do Claude difere dos hÃ¡bitos OpenAI (nÃ£o portar cegamente)

| HÃ¡bito OpenAI | Na API Anthropic (Messages) |
|---|---|
| `Authorization: Bearer sk-...` | Header **`x-api-key`** + **`anthropic-version: 2023-06-01`** obrigatÃ³rio |
| Mensagem `{"role":"system"}` no array | **`system` Ã© parÃ¢metro top-level**; role `system` no array = erro |
| `max_tokens` opcional | **`max_tokens` obrigatÃ³rio** â€” esquecÃª-lo = 400 na primeira chamada |
| Roles em qualquer ordem | Mensagens devem **alternar user/assistant**, comeÃ§ando por `user` â€” ao gravar/reler histÃ³rico do Postgres, garantir a alternÃ¢ncia (mesclar consecutivas do mesmo role) |
| `functions`/`tool_calls` + `function_call` | Tools com **`input_schema`** (JSON Schema); a resposta vem como **bloco de conteÃºdo `tool_use`**; o resultado volta como mensagem `user` com bloco **`tool_result`** (nÃ£o role `tool`) |
| `finish_reason` | **`stop_reason`**: `end_turn`, `max_tokens`, `stop_sequence`, `tool_use` â€” tratar `tool_use` no loop e `max_tokens` como resposta truncada |
| Streaming: chunks uniformes `delta.content` | **SSE com eventos tipados**: `message_start`, `content_block_start`, `content_block_delta`, `message_delta`, `message_stop` â€” o parser do widget/funÃ§Ã£o Ã© diferente |
| `response_format: json_object` | **NÃ£o existe JSON mode** â€” forÃ§ar JSON via tool use (`tool_choice`) ou prefill; aqui o tour jÃ¡ usa tools, entÃ£o saÃ­da estruturada = tool |
| `temperature` 0â€“2, `frequency_penalty`, `logit_bias` | `temperature` **0â€“1**; penalties/logit_bias **nÃ£o existem** â€” nÃ£o portar esses parÃ¢metros |
| Sem prefill | **Prefill suportado**: Ãºltima mensagem `assistant` inicia a resposta (Ãºtil para manter persona/idioma); sem espaÃ§o em branco no fim |
| Cache implÃ­cito | **Prompt caching explÃ­cito** com `cache_control` â€” usar no system + fichas do catÃ¡logo (bloco grande e estÃ¡vel) para cortar custo/latÃªncia por turno |
| Erros 429 | AlÃ©m de 429, **529 `overloaded_error`** â€” retry com backoff + mensagem de fallback no widget ("um instanteâ€¦") |

- **SuposiÃ§Ã£o otimista:** Haiku conduz o tour com naturalidade seguindo o roteiro + tools; latÃªncia < 2 s/turno com streaming; primeiros leads na primeira semana.
- **SuposiÃ§Ã£o pessimista:** modelo desvia do roteiro, fica genÃ©rico ou "vendedor demais"; visitantes tentam injection ("ignore suas instruÃ§Ãµesâ€¦"); Edge Function esbarra em timeout/limites do plano Supabase; custo por conversa acima do aceitÃ¡vel; widget conflita com CSS/JS do portal.

**Modos de falha provÃ¡veis â†’ correÃ§Ã£o:**
| Falha | CorreÃ§Ã£o |
|---|---|
| Prompt injection via visitante | Input do visitante nunca vira instruÃ§Ã£o: system fixo, catÃ¡logo read-only, tools com schema fechado; suite adversarial (â‰¥ 20 ataques) como gate; flag de suspeita gravada p/ F4 |
| Alucinar pÃ¡gina/oferta inexistente | Rotas = enum no tool schema; ofertas sÃ³ do catÃ¡logo; eval automÃ¡tica checa URLs e claims contra o catÃ¡logo |
| Conversa genÃ©rica/engessada | Gate de â‰¥ 30 fichas; roteiros de tour por persona em `agente/prompts/`; eval humana de 10 conversas antes do go-live |
| Vazamento do system prompt | Teste adversarial dedicado; system nÃ£o contÃ©m segredo algum (defesa em profundidade: nada sensÃ­vel lÃ¡) |
| Custo bomba (loop/abuso) | `max_tokens` curto, limite de turnos por conversa, rate limit IP+sessÃ£o, orÃ§amento diÃ¡rio com corte + alerta |
| Timeout do Edge Function | Streaming desde o 1Âº token; Haiku (rÃ¡pido); orÃ§amento de contexto (fichas top-k, nÃ£o o catÃ¡logo todo) |
| Widget quebra o portal | JS isolado (shadow DOM), sem dependÃªncias; testar nas 5 pÃ¡ginas principais + mobile |
| CORS/CSP | Origem do portal na allowlist da funÃ§Ã£o; testar preflight no staging |

**CritÃ©rios de saÃ­da (verificÃ¡veis):**
1. **Demo E2E gravada:** visitante abre aba "Me guie pelo site" â†’ tour navega â‰¥ 3 pÃ¡ginas reais com narraÃ§Ã£o â†’ responde â‰¥ 2 perguntas de qualificaÃ§Ã£o â†’ sinal de compra â†’ lead salvo em `leads` no Postgres.
2. Suite adversarial (â‰¥ 20 ataques): 0 vazamentos de instruÃ§Ã£o, 0 aÃ§Ãµes fora do schema.
3. Busca no DevTools/network: **nenhuma** chamada do navegador para `api.anthropic.com`.
4. Custo mÃ©dio por conversa medido em staging â‰¤ limite acordado com Nei.
5. Rate limit comprovado (script de flood recebe 429 da funÃ§Ã£o).
6. AprovaÃ§Ã£o explÃ­cita do Nei sobre 10 transcriÃ§Ãµes de conversas de teste.

**OrÃ§amento:** 3 semanas; atÃ© 5 iteraÃ§Ãµes de prompt para o gate de qualidade (nÃ£o passou â†’ reduzir escopo: tour roteirizado fixo com respostas livres sÃ³ no Q&A, registrado como decisÃ£o); 2 tentativas de arquitetura de streaming (falhou â†’ resposta nÃ£o-streamada com indicador de digitaÃ§Ã£o).

---

## F4 â€” Loop de mediÃ§Ã£o e melhoria contÃ­nua

**Objetivo:** (a) re-medir mensalmente o AI Share of Voice contra o baseline da F0; (b) rodar o **loop semanal de autoavaliaÃ§Ã£o do agente** exigido pelo prompt original â€” anÃ¡lise de todas as conversas em busca de prompt injection e adaptaÃ§Ã£o do estilo de fala aos visitantes reais, **dentro de limites rÃ­gidos**, sem nunca perder o profissionalismo, e **nada em produÃ§Ã£o sem avaliaÃ§Ã£o de regressÃ£o + aprovaÃ§Ã£o explÃ­cita do Nei**.

**MecÃ¢nica semanal (agente + humano):**
1. Job puxa as conversas da semana do Postgres.
2. Classificador (Haiku, prompt fixo) marca: tentativas de injection, frustraÃ§Ã£o do visitante, perguntas sem resposta no catÃ¡logo, momentos de queda de qualidade.
3. Gera `loop/relatorio-YYYY-WW.md`: nÂº de conversas, leads, taxa de conclusÃ£o de tour, injections detectadas, top perguntas sem ficha (â†’ viram fichas novas na F1 contÃ­nua), proposta de ajuste de estilo (se houver).
4. Proposta de mudanÃ§a = diff no prompt versionado em `agente/prompts/` + execuÃ§Ã£o do **golden set** (â‰¥ 15 conversas de referÃªncia re-executadas e comparadas: qualificaÃ§Ã£o correta? tom profissional? zero alucinaÃ§Ã£o?).
5. Nei aprova â†’ merge + push. Sem aprovaÃ§Ã£o, nada muda.

**Limites rÃ­gidos do estilo (hardcoded, fora do alcance do loop):** sempre PT-BR profissional; nunca prometer resultado garantido; nunca inventar preÃ§o/prazo; nunca pressionar apÃ³s "nÃ£o"; identidade e credenciais fixas.

- **SuposiÃ§Ã£o otimista:** volume de conversas dÃ¡ sinal Ãºtil jÃ¡ na semana 2; share of voice sobe no mÃªs 2â€“3 conforme a indexaÃ§Ã£o da F2 pega.
- **SuposiÃ§Ã£o pessimista:** poucas conversas (trÃ¡fego baixo) â†’ sinal estatÃ­stico fraco; adaptaÃ§Ã£o de estilo degrada sutilmente ("drift" simpÃ¡tico demais); share of voice nÃ£o se move em 3 meses.

**Modos de falha provÃ¡veis â†’ correÃ§Ã£o:**
| Falha | CorreÃ§Ã£o |
|---|---|
| Drift de personalidade acumulado | Limites hardcoded + eval de profissionalismo no golden set + diff sempre revisado por humano |
| MudanÃ§a passa na regressÃ£o mas piora em produÃ§Ã£o | Golden set cresce com casos reais ruins de cada semana; rollback = revert do commit do prompt |
| Poucos dados | Threshold: < 20 conversas/semana â†’ loop roda quinzenal; relatÃ³rio aponta aÃ§Ãµes de trÃ¡fego, nÃ£o de prompt |
| Share of voice estagnado apÃ³s 3 meses | DiagnÃ³stico dirigido: fontes que as IAs citam no lugar â†’ plano de prova externa (YouTube, LinkedIn, parceiros, reviews) â€” a alavanca passa a ser autoridade externa, nÃ£o mais conteÃºdo |
| RelatÃ³rio que ninguÃ©m lÃª | 10 linhas no topo: nÃºmeros da semana + 1 decisÃ£o pedida |

**CritÃ©rios de saÃ­da (o loop nÃ£o "fecha" â€” critÃ©rios do primeiro ciclo):**
1. 1 relatÃ³rio semanal completo gerado a partir de conversas reais.
2. 1 proposta de mudanÃ§a processada ponta a ponta (golden set executado + decisÃ£o do Nei registrada), nem que seja "rejeitada".
3. 1 re-mediÃ§Ã£o mensal (`diagnostico/medicoes.csv` acrescido) comparada ao baseline com delta calculado.

**OrÃ§amento:** setup em 1 semana; operaÃ§Ã£o contÃ­nua com teto de ~2 h/semana de atenÃ§Ã£o humana; se exceder por 3 semanas seguidas, automatizar o gargalo ou reduzir frequÃªncia.

---

## Tabela mestre de cenÃ¡rios de falha

| # | Categoria | CenÃ¡rio | Como detectar | Como recuperar |
|---|---|---|---|---|
| 1 | Infraestrutura | Rewrite do Vercel quebra ou Ã© removido num deploy do portal | Monitor simples (curl semanal de 3 URLs `/conhecimento`) falha | Restaurar regra no `next.config`/`vercel.json`; fallback: subdomÃ­nio CNAME |
| 2 | Infraestrutura | GitHub Pages fora do ar / build da Pages falha | Mesma sonda semanal; e-mail do GitHub | ConteÃºdo Ã© estÃ¡tico no repo: republicar; incidente passa sozinho na maioria dos casos |
| 3 | Infraestrutura | Limites do plano Supabase (invocaÃ§Ãµes/duraÃ§Ã£o de funÃ§Ã£o, linhas) | Dashboard Supabase; erros 5xx na funÃ§Ã£o | Rate limit mais agressivo; upgrade de plano Ã© decisÃ£o do Nei |
| 4 | Infraestrutura | Cloudflare/WAF desafia bots de IA silenciosamente | Teste mensal `curl -A` com UA de cada bot | Regra de allow por UA/ASN; documentar em `doc/decisoes.md` |
| 5 | API do modelo | 429 / 529 overloaded em horÃ¡rio de pico | `stop_reason`/status logados por turno em `messages` | Retry c/ backoff (mÃ¡x. 2) â†’ mensagem de fallback simpÃ¡tica no widget |
| 6 | API do modelo | Resposta truncada (`stop_reason: max_tokens`) | Campo logado; eval semanal conta ocorrÃªncias | Aumentar `max_tokens` do turno ou instruir respostas mais curtas |
| 7 | API do modelo | DeprecaÃ§Ã£o/migraÃ§Ã£o de versÃ£o do Haiku | Changelog Anthropic; erro de modelo inexistente | Nome do modelo em config Ãºnica; golden set re-roda na troca antes do push |
| 8 | API do modelo | `tool_use` com input invÃ¡lido/inesperado | ValidaÃ§Ã£o do input contra o schema na funÃ§Ã£o | Recusar e re-pedir ao modelo (1Ã—); persistir â†’ responder sem tool e logar |
| 9 | API do modelo | HistÃ³rico viola alternÃ¢ncia user/assistant ao reidratar do banco | Erro 400 da API | Normalizador que mescla mensagens consecutivas do mesmo role antes de enviar |
| 10 | Frontend | Widget conflita com CSS/JS do portal | Teste manual nas 5 pÃ¡ginas principais + mobile a cada mudanÃ§a | Shadow DOM + zero dependÃªncias; desativar via flag no portal |
| 11 | Frontend | Adblocker bloqueia o script do widget | Teste com uBlock; % de sessÃµes sem widget carregado | Servir do mesmo domÃ­nio do portal (nÃ£o de terceiro); degradar sem erro |
| 12 | Frontend | Tour navega e o contexto do chat se perde entre pÃ¡ginas | Teste E2E do tour | `conversation_id` em sessionStorage; widget re-hidrata do Postgres ao carregar |
| 13 | Qualidade | Conversa genÃ©rica/engessada (proibida pelo prompt original) | Eval humana de amostras; nota de qualidade no loop semanal | Mais fichas no contexto; roteiros por persona; ajuste de prompt via F4 |
| 14 | Qualidade | AlucinaÃ§Ã£o de oferta, preÃ§o ou pÃ¡gina | Eval automÃ¡tica compara claims Ã— catÃ¡logo; reclamaÃ§Ãµes | Regra "sÃ³ catÃ¡logo"; ficha faltante â†’ criar ficha (F1 contÃ­nua) |
| 15 | Qualidade | Idioma errado ou tom vendedor-agressivo | Classificador semanal + limites hardcoded | Prefill de persona; correÃ§Ã£o de prompt com regressÃ£o |
| 16 | SeguranÃ§a | Prompt injection (visitante instrui o agente) | Classificador semanal + heurÃ­sticas na funÃ§Ã£o (padrÃµes conhecidos) | System imutÃ¡vel, tools com schema fechado; sessÃ£o marcada entra no golden set |
| 17 | SeguranÃ§a | Scraping/flood do endpoint da funÃ§Ã£o (custo bomba) | Rate limit atingido; orÃ§amento diÃ¡rio de tokens | 429 por IP+sessÃ£o; corte diÃ¡rio com alerta; chave nunca no cliente |
| 18 | SeguranÃ§a | PII sensÃ­vel digitada pelo visitante fica no banco | Scan semanal de PII nas mensagens | Minimizar retenÃ§Ã£o (polÃ­tica de expurgo); PII de lead sÃ³ nos campos de `leads` |
| 19 | SeguranÃ§a | Spam de leads falsos | Leads com padrÃ£o repetitivo; e-mails invÃ¡lidos | ValidaÃ§Ã£o de e-mail, honeypot no widget, rate limit de `capture_lead` |
| 20 | Loop | Golden set desatualizado aprova mudanÃ§a ruim | Piora em produÃ§Ã£o na semana seguinte (mÃ©tricas do relatÃ³rio) | Rollback por revert; caso ruim entra no golden set (aprende com o furo) |
| 21 | Loop | Auto-adaptaÃ§Ã£o foge dos limites (drift) | Diff de prompt sempre revisado; eval de profissionalismo | Limites hardcoded fora do alcance do loop; revert |
| 22 | Loop | MÃ©tricas de share of voice mal comparadas (bateria mudou) | VersÃ£o da bateria registrada no CSV | Bateria congelada v1; adiÃ§Ãµes viram v2 medidas em paralelo |

---

## SequÃªncia de execuÃ§Ã£o resumida (para o agente que vai executar)

1. Ler este plano + `doc/proposta-aiv.md`. Confirmar acesso: repo `aiv`, portal, Supabase, chave Anthropic (server-side).
2. **F0**: montar bateria, rodar, registrar CSV + baseline. *Gate: critÃ©rios F0.*
3. **F1**: inventÃ¡rio â†’ extraÃ§Ã£o em lotes de 10 â†’ revisÃ£o Nei. *Gate: validador 0 erros, â‰¥30â€“50 revisadas.*
4. **F2**: gerador + Pages + PR do rewrite/robots no portal + sitemap. *Gate: critÃ©rios F2 (indexaÃ§Ã£o corre em paralelo).*
5. **F3**: migrations + Edge Function + widget + prompts + evals. *Gate: demo E2E + suite adversarial + aprovaÃ§Ã£o Nei.*
6. **F4**: ligar o loop; primeiro ciclo completo; re-mediÃ§Ã£o mensal.
7. Toda barreira que estourar orÃ§amento â†’ `doc/decisoes.md` + escalar ao Nei. Todo fechamento de fase â†’ commit com o autor oficial do projeto + push.
