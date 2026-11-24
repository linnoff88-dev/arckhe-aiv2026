# AIV 2026 â€” AI Visibility como serviÃ§o (AEO/GEO)

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Material completo do serviÃ§o de **AI Visibility**: tornar uma empresa encontrÃ¡vel, citÃ¡vel e recomendÃ¡vel por IAs pÃºblicas (ChatGPT, Claude, Gemini, Perplexity) e instalar um agente de chat comercial no site dela. Este repo tem o **mÃ©todo replicÃ¡vel** (playbook), a **prova** (case do cliente-zero, ARCKHÉ) e este **guia para comeÃ§ar do zero**.

**Guia visual:** https://linnoff88-dev.github.io/

## Estrutura

```
aiv2026/
â”œâ”€â”€ README.md                # este guia â€” do zero Ã  operaÃ§Ã£o contÃ­nua
â”œâ”€â”€ playbook-aeo-geo.md      # O MÃ‰TODO â€” 5 fases (F0â€“F4) abstraÃ­das para qualquer cliente:
â”‚                            # passos, critÃ©rios de saÃ­da, orÃ§amentos, armadilhas reais,
â”‚                            # o que adaptar por cliente, resumo comercial.
â”œâ”€â”€ guia/index.html          # versÃ£o visual deste guia (GitHub Pages)
â””â”€â”€ case-ARCKHÉ/              # O EXEMPLO â€” execuÃ§Ã£o completa no cliente-zero:
    â”œâ”€â”€ prompt-war-game-portugues.md              # o prompt original que gerou o plano
    â”‚                                             # (reutilizÃ¡vel: troque os [placeholders])
    â”œâ”€â”€ plano-aiv.md                              # plano war-game original (tabelas de
    â”‚                                             # modos de falha, suposiÃ§Ãµes, gates)
    â”œâ”€â”€ o-que-foi-feito-aiv.md                    # o que existe construÃ­do + runbook
    â”‚                                             # operacional + pendÃªncias
    â””â”€â”€ relatorio-processo-completo-2026-07-10.md # narrativa: decisÃµes, riscos,
                                                  # verificaÃ§Ãµes, o que fez dar certo
```

## O fluxo em uma linha

```
F0 DiagnÃ³stico â”€â”€â–º F1 CatÃ¡logo â”€â”€â–º F2 PublicaÃ§Ã£o â”€â”€â–º F3 Agente â”€â”€â–º F4 Loop
  (a rÃ©gua)        (o conteÃºdo)    (a exposiÃ§Ã£o)     (a conversÃ£o)  (a prova)
```

## As 5 estratÃ©gias que sustentam tudo

Estas regras valem em todas as fases â€” foram elas que fizeram o cliente-zero dar certo:

1. **Nenhuma fase fecha "no olho".** Todo critÃ©rio de saÃ­da Ã© um comando executado com resultado real (curl com user-agent de bot, query no banco, flood de rate limit) â€” nunca uma opiniÃ£o.
2. **Nunca inventar dado do cliente.** Toda afirmaÃ§Ã£o vem de fonte real (site, cÃ³digo, documento, conversa com o dono). Sem confirmaÃ§Ã£o â†’ marca `PENDENTE`, e o conteÃºdo pÃºblico filtra os PENDENTE.
3. **Medir antes de mexer.** Sem o baseline da F0, nenhum resultado posterior Ã© demonstrÃ¡vel â€” e a demonstraÃ§Ã£o Ã© o produto.
4. **Testar local antes de publicar** toda mudanÃ§a de infraestrutura. No cliente-zero isso pegou 2 bugs que sÃ³ apareceriam em produÃ§Ã£o (link errado no portal; rewrite vazando o domÃ­nio da hospedagem).
5. **Nada de agente em produÃ§Ã£o sem aprovaÃ§Ã£o explÃ­cita do cliente** (10 transcriÃ§Ãµes revisadas antes do go-live; depois, toda mudanÃ§a de prompt passa por golden set + aprovaÃ§Ã£o).

---

## Comece do zero (passo a passo)

### Passo 0 â€” Prepare o terreno

```bash
git clone https://github.com/linnoff88-dev/aiv2026
cat aiv2026/playbook-aeo-geo.md     # leia ANTES de executar qualquer coisa
```

O que vocÃª precisa ter: acesso ao domÃ­nio/site do cliente (para proxy e robots.txt), 1â€“2 h/semana do cliente para revisÃ£o durante o catÃ¡logo, um decisor para aprovar o agente, hospedagem estÃ¡tica gratuita (GitHub Pages), um Postgres serverless (Supabase) e uma chave de LLM que **nunca** toca o navegador.

### Passo 1 â€” Gere o seu plano war-game

Abra `case-ARCKHÉ/prompt-war-game-portugues.md`, troque os `[placeholders]` pelo projeto do cliente novo e rode numa IA capaz. O resultado Ã© um plano no formato do `case-ARCKHÉ/plano-aiv.md` â€” fases com suposiÃ§Ãµes otimista/pessimista, modos de falha com correÃ§Ã£o e critÃ©rios de saÃ­da verificÃ¡veis. **Planeje as barreiras antes de escrever uma linha de cÃ³digo.**

### Passo 2 â€” F0: meÃ§a o baseline (2 dias)

1. Levante com o cliente ~20 perguntas **neutras** que o pÃºblico-alvo faria a uma IA (sem citar a marca â€” prompt enviesado invalida a mediÃ§Ã£o).
2. **Congele a bateria como v1** â€” nunca altere depois; adiÃ§Ãµes viram v2 medida em paralelo, senÃ£o a comparaÃ§Ã£o mensal quebra.
3. Rode cada prompt **3Ã—** em cada IA disponÃ­vel (mede-se distribuiÃ§Ã£o, nÃ£o foto).
4. Registre em CSV: data, ferramenta, prompt, execuÃ§Ã£o, cliente citado? (sim/nÃ£o/parcial), concorrentes citados, **fontes citadas**, erros factuais.
5. Escreva o baseline: % de apariÃ§Ã£o por ferramenta, top concorrentes, top fontes, erros. As fontes que as IAs citam **no lugar** do cliente sÃ£o o mapa de onde a autoridade dele precisa existir.

*No cliente-zero: 0% de apariÃ§Ã£o em 52 mediÃ§Ãµes + colisÃ£o de nome com Ã³rgÃ£o pÃºblico homÃ´nimo.*

### Passo 3 â€” F1: escreva o catÃ¡logo (~50 fichas, 1â€“2 semanas)

Fichas Markdown + front matter YAML numa pasta versionada (`catalogo/`), por tipo: institucional, produtos/serviÃ§os, FAQ (derivada da bateria F0 â€” perguntas com demanda comprovada), portfÃ³lio, cases. Campos obrigatÃ³rios:

```yaml
slug, tipo, titulo, resumo, status, fonte, confianca, atualizado_em, relacionados
# regra dura: sem confirmaÃ§Ã£o â†’ confianca: PENDENTE (o validador rejeita publicar PENDENTE)
```

ExtraÃ§Ã£o em **lotes de 10** com revisÃ£o do cliente por lote (a revisÃ£o Ã© o caminho crÃ­tico â€” nunca espere as 50; a F2 pode partir com 20 revisadas). Pergunte cedo: "o que vocÃª vende de verdade? o que Ã© gratuito?" â€” o modelo de negÃ³cio que o cliente descreve em conversa quase nunca estÃ¡ documentado, e no cliente-zero mudou 3Ã— durante a escrita.

### Passo 4 â€” F2: publique para as IAs (1 semana + janela de indexaÃ§Ã£o)

1. **Gerador estÃ¡tico prÃ³prio** (catÃ¡logo â†’ HTML, sem dependÃªncias): resposta direta no 1Âº parÃ¡grafo, nÃºmeros/datas/listas, JSON-LD por tipo (`Organization`, `Course`, `FAQPage`, `Person`, `Article`), `canonical` no domÃ­nio do cliente, data de atualizaÃ§Ã£o visÃ­vel, `sitemap.xml`, `robots.txt` e `api/*.json` (a "API" estÃ¡tica que o agente consome).
2. **Hospedagem**: GitHub Pages num repo pÃºblico dedicado (o repo do programa continua privado).
3. **Proxy no domÃ­nio do cliente** (`dominio.com/conhecimento/*` â†’ Pages) â€” a autoridade acumula no domÃ­nio dele. âš ï¸ Armadilha real: rewrites nativos de framework podem vazar o domÃ­nio da hospedagem no redirect de barra final â€” teste com build local + curl comparando headers **antes** de publicar.
4. **robots.txt** liberando explicitamente os bots de IA: `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Googlebot`, `Bingbot` â€” e apontando o `Sitemap:`.
5. **Envie o sitemap ao Google e ao Bing** (ver seÃ§Ã£o "IndexaÃ§Ã£o" abaixo).

Gates (todos por comando): pÃ¡ginas respondem 200 no domÃ­nio do cliente com conteÃºdo no HTML; `curl -A "<UA de cada bot>"` retorna 200; JSON-LD validado; sitemap acessÃ­vel e enviado.

### Passo 5 â€” F3: instale o agente (2â€“3 semanas)

Arquitetura: widget vanilla JS em **shadow DOM** â†’ **Edge Function serverless** (a chave do modelo fica no servidor) â†’ LLM barato/rÃ¡pido â†’ **Postgres** com as tabelas:

```
conversations   # sessÃµes (token anÃ´nimo)
messages        # histÃ³rico por turno
leads           # capturas do agente
catalogo_fichas # o catÃ¡logo dentro do banco (fonte do contexto do agente)
injection_flags # suspeitas de prompt injection (alimenta o loop F4)
```

DecisÃµes que transferem para qualquer cliente: navegaÃ§Ã£o e captura = **tool use com schema fechado** (`navigate_to(rota)` com rota em enum â€” o modelo nÃ£o inventa URL; `capture_lead(...)`); **catÃ¡logo como Ãºnica fonte** ("se nÃ£o estÃ¡ no catÃ¡logo, diga que nÃ£o estÃ¡ registrado e ofereÃ§a contato"); rate limit por IP+sessÃ£o + `max_tokens` curto + limite de turnos; banco **dedicado** se o cliente jÃ¡ tem infra de produÃ§Ã£o.

**O cÃ©rebro: por que OpenRouter como padrÃ£o.** A Edge Function nÃ£o chama a API do provedor do modelo diretamente â€” chama o [OpenRouter](https://openrouter.ai), que expÃµe centenas de modelos atrÃ¡s de **um Ãºnico endpoint no formato OpenAI** (`chat/completions`). As razÃµes, na ordem que pesaram no cliente-zero:

1. **Um formato sÃ³.** As APIs dos provedores divergem em detalhes traiÃ§oeiros (autenticaÃ§Ã£o, onde vai o system prompt, `max_tokens` obrigatÃ³rio ou nÃ£o, formato de tool use, eventos de streaming). O plano original tinha uma tabela inteira de diferenÃ§as OpenAIÃ—Anthropic para nÃ£o portar cÃ³digo Ã s cegas â€” o OpenRouter normaliza tudo pro formato OpenAI e essa tabela deixa de ser problema.
2. **Trocar de modelo = trocar uma string.** Se o modelo escolhido ficar caro, lento ou for descontinuado, muda-se o nome do modelo na config â€” sem reescrever a integraÃ§Ã£o. Bom para testar alternativas no gate de qualidade.
3. **Dashboard de custo por requisiÃ§Ã£o/modelo** â€” Ã© onde se mede o gate "custo mÃ©dio por conversa â‰¤ teto acordado", sem instrumentaÃ§Ã£o prÃ³pria.
4. **Uma chave sÃ³, no servidor.** A chave do OpenRouter vive como secret da Edge Function; o navegador nunca a vÃª.

Trade-off honesto: Ã© um intermediÃ¡rio (pequena latÃªncia e margem sobre o preÃ§o do modelo) e recursos nativos especÃ­ficos de um provedor podem nÃ£o estar disponÃ­veis. Para chat de site com modelo barato, a simplicidade vence. *No cliente-zero: Claude Haiku via OpenRouter â€” rÃ¡pido e barato o suficiente para chat, bom o suficiente para seguir roteiro + tools.*

Gates antes do go-live (nenhum Ã© opcional): demo E2E com lead **confirmado com query no banco**; suÃ­te adversarial â‰¥20 ataques contra a funÃ§Ã£o **publicada** (0 vazamentos, 0 aÃ§Ãµes fora do schema); DevTools sem nenhuma chamada do navegador Ã  API do modelo; rate limit comprovado com flood; custo por conversa â‰¤ teto acordado; **cliente aprova 10 transcriÃ§Ãµes**.

### Passo 6 â€” F4: ligue o loop e prove o delta (contÃ­nuo)

Instale os **4 sinais** antes de esperar trÃ¡fego (pÃ¡ginas novas costumam nascer sem analytics â€” no cliente-zero, as pÃ¡ginas atrÃ¡s do proxy estÃ¡tico escapavam do analytics do site e precisaram de contadores prÃ³prios):

1. Visitas do site principal (o analytics que o cliente jÃ¡ tem).
2. Visitas Ã s pÃ¡ginas de conhecimento (contador prÃ³prio se o proxy escapar do analytics).
3. Uso do agente (as tabelas do Postgres).
4. **AI Share of Voice**: re-rode a bateria v1 mensalmente e calcule o delta contra o baseline â€” este Ã© o nÃºmero do case.

Loop semanal (com â‰¥20 conversas/semana; menos â†’ quinzenal): classificador marca injection/frustraÃ§Ã£o/perguntas sem ficha â†’ relatÃ³rio de 10 linhas â†’ perguntas sem ficha viram fichas novas â†’ mudanÃ§a de prompt sÃ³ com golden set + aprovaÃ§Ã£o. Share of voice estagnado apÃ³s 3 meses â†’ a alavanca vira **autoridade externa** (as fontes que as IAs citam no lugar do cliente).

---

## OperaÃ§Ã£o contÃ­nua (depois que estÃ¡ no ar)

Toda atualizaÃ§Ã£o de conteÃºdo percorre **trÃªs destinos**: o site pÃºblico, o banco do agente e os buscadores. Esquecer qualquer um deles deixa uma superfÃ­cie desatualizada.

### 1. Atualizar uma ficha â†’ republicar o site

```bash
# edite a ficha em catalogo/<tipo>/<slug>.md (com fonte real; sem confirmaÃ§Ã£o â†’ PENDENTE)
node scripts/gerar-site.mjs        # regenera conhecimento/ (HTML + JSON-LD + sitemap + api/*.json)
# copie a saÃ­da para o clone do repo pÃºblico do site e faÃ§a push
# o deploy do Pages Ã© automÃ¡tico; o sitemap.xml sai com as novas datas de atualizaÃ§Ã£o
```

### 2. Atualizar o banco do agente

O agente responde a partir da tabela `catalogo_fichas` no Postgres â€” **nÃ£o** lÃª os arquivos MD. Depois de mudar qualquer ficha:

```bash
node scripts/sync-catalogo-supabase.mjs   # catalogo/ â†’ tabela catalogo_fichas
```

Sem esse sync, o site diz uma coisa e o agente diz outra. Se a mudanÃ§a foi no **prompt** do agente (nÃ£o no catÃ¡logo), o caminho Ã© outro: golden set re-executado + aprovaÃ§Ã£o do cliente antes do deploy.

### 2b. Trocar o modelo (cÃ©rebro) do agente

Uma das razÃµes do OpenRouter como padrÃ£o (ver F3): **trocar de modelo Ã© trocar uma string** â€” o secret `CHAT_MODEL_ID` da Edge Function. Mas nunca sem os gates de seguranÃ§a. Um script de troca deve:

1. **Validar na OpenRouter** que o modelo existe **e suporta tool use** â€” o agente depende de tools de schema fechado (`navigate_to`, `capture_lead`); um modelo sem tools quebra tudo. Abortar se nÃ£o.
2. **Setar o secret** (`CHAT_MODEL_ID`) e registrar qual era o modelo anterior (para rollback).
3. **Smoke-testar** contra a funÃ§Ã£o publicada, com retry (o secret novo leva alguns segundos atÃ© o runtime reiniciar).
4. **Re-rodar a suÃ­te adversarial** contra o modelo novo â€” o mesmo gate do go-live (â‰¥20 ataques, 0 vazamentos, 0 aÃ§Ãµes fora do schema). A decisÃ£o final continua humana: revisar as transcriÃ§Ãµes antes de aprovar.

No cliente-zero isso Ã© `scripts/trocar-modelo.mjs` (ver `case-ARCKHÉ/o-que-foi-feito-aiv.md`): `node scripts/trocar-modelo.mjs <modelo>` faz os 4 passos; rollback Ã© a mesma chamada com o modelo antigo. **Escolha do modelo**: um LLM barato e rÃ¡pido com tool use disciplinado (o cliente-zero usa Claude Haiku); o dashboard da OpenRouter dÃ¡ o custo real por conversa para comparar candidatos A/B antes de trocar.

### 3. IndexaÃ§Ã£o: como o `/conhecimento` Ã© atualizado no Google e no Bing

**Setup inicial (uma vez):**
1. Verifique a propriedade do domÃ­nio no [Google Search Console](https://search.google.com/search-console) e no [Bing Webmaster Tools](https://www.bing.com/webmasters) (verificaÃ§Ã£o por DNS ou meta tag).
2. Envie o sitemap: `https://dominio-do-cliente/conhecimento/sitemap.xml` em **Sitemaps â†’ Adicionar** (nos dois).
3. PeÃ§a **indexaÃ§Ã£o manual** das ~20 pÃ¡ginas estratÃ©gicas (Search Console â†’ InspeÃ§Ã£o de URL â†’ Solicitar indexaÃ§Ã£o) â€” acelera a primeira onda.

**A cada atualizaÃ§Ã£o de conteÃºdo:**
- O `sitemap.xml` regenerado jÃ¡ sai com o `lastmod` novo â€” Google e Bing re-rastreiam sozinhos a partir dele; **nÃ£o precisa reenviar o sitemap** a cada mudanÃ§a.
- MudanÃ§a importante numa pÃ¡gina estratÃ©gica â†’ vale pedir reindexaÃ§Ã£o manual daquela URL especÃ­fica.

**O que esperar e verificar:**
- Janela de indexaÃ§Ã£o: **2â€“6 semanas** para a primeira onda. NÃ£o bloqueia as fases seguintes â€” corre em paralelo.
- Gate verificÃ¡vel: Search Console mostrando **â‰¥10 pÃ¡ginas indexadas** (relatÃ³rio "PÃ¡ginas").
- Teste mensal dos bots de IA (WAF/CDN pode passar a bloqueÃ¡-los silenciosamente): `curl -A "OAI-SearchBot" https://dominio/conhecimento/` deve retornar 200 com HTML.
- Os bots de **IA** (OAI-SearchBot, ClaudeBot, PerplexityBot) nÃ£o dependem do Search Console â€” eles seguem o `robots.txt` e o sitemap direto. O Search Console/Bing cobrem Google AI Overviews/Gemini e Bing/Copilot, respectivamente.

---

## Resultado do cliente-zero (resumo)

- **Antes (F0):** 0% de apariÃ§Ã£o do ARCKHÉ em 52 mediÃ§Ãµes de prompts neutros; colisÃ£o de nome com Ã³rgÃ£o pÃºblico homÃ´nimo.
- **ConstruÃ­do:** 54 fichas de catÃ¡logo â†’ site indexÃ¡vel em `ARCKHÉ AI/conhecimento/*` (JSON-LD, sitemap, bots de IA liberados e testados) â†’ agente de chat com gates de seguranÃ§a comprovados (22 ataques, 0 vazamentos) â†’ 4 sinais de mediÃ§Ã£o instalados.
- **Depois:** re-mediÃ§Ã£o mensal em andamento (janela de indexaÃ§Ã£o de 2â€“6 semanas a partir de 2026-07-10).

*Docs do cliente-zero copiados do repo privado do programa em 2026-07-10.*

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>