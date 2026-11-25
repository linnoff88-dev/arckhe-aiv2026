# AIV 2026 ê¢â¬â AI Visibility como serviêÂ§o (AEO/GEO)

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Material completo do serviêÂ§o de **AI Visibility**: tornar uma empresa encontrêÂ¡vel, citêÂ¡vel e recomendêÂ¡vel por IAs pêÂºblicas (ChatGPT, Claude, Gemini, Perplexity) e instalar um agente de chat comercial no site dela. Este repo tem o **mêÂ©todo replicêÂ¡vel** (playbook), a **prova** (case do cliente-zero, ARCKHê) e este **guia para comeêÂ§ar do zero**.

**Guia visual:** https://linnoff88-dev.github.io/

## Estrutura

```
aiv2026/
ê¢âÅê¢ââ¬ê¢ââ¬ README.md                # este guia ê¢â¬â do zero êÂ  operaêÂ§êÂ£o contêÂ­nua
ê¢âÅê¢ââ¬ê¢ââ¬ playbook-aeo-geo.md      # O Mêâ°TODO ê¢â¬â 5 fases (F0ê¢â¬âF4) abstraêÂ­das para qualquer cliente:
ê¢ââ                            # passos, critêÂ©rios de saêÂ­da, orêÂ§amentos, armadilhas reais,
ê¢ââ                            # o que adaptar por cliente, resumo comercial.
ê¢âÅê¢ââ¬ê¢ââ¬ guia/index.html          # versêÂ£o visual deste guia (GitHub Pages)
ê¢ââê¢ââ¬ê¢ââ¬ case-ARCKHê/              # O EXEMPLO ê¢â¬â execuêÂ§êÂ£o completa no cliente-zero:
    ê¢âÅê¢ââ¬ê¢ââ¬ prompt-war-game-portugues.md              # o prompt original que gerou o plano
    ê¢ââ                                             # (reutilizêÂ¡vel: troque os [placeholders])
    ê¢âÅê¢ââ¬ê¢ââ¬ plano-aiv.md                              # plano war-game original (tabelas de
    ê¢ââ                                             # modos de falha, suposiêÂ§êÂµes, gates)
    ê¢âÅê¢ââ¬ê¢ââ¬ o-que-foi-feito-aiv.md                    # o que existe construêÂ­do + runbook
    ê¢ââ                                             # operacional + pendêÂªncias
    ê¢ââê¢ââ¬ê¢ââ¬ relatorio-processo-completo-2026-07-10.md # narrativa: decisêÂµes, riscos,
                                                  # verificaêÂ§êÂµes, o que fez dar certo
```

## O fluxo em uma linha

```
F0 DiagnêÂ³stico ê¢ââ¬ê¢ââ¬ê¢âÂº F1 CatêÂ¡logo ê¢ââ¬ê¢ââ¬ê¢âÂº F2 PublicaêÂ§êÂ£o ê¢ââ¬ê¢ââ¬ê¢âÂº F3 Agente ê¢ââ¬ê¢ââ¬ê¢âÂº F4 Loop
  (a rêÂ©gua)        (o conteêÂºdo)    (a exposiêÂ§êÂ£o)     (a conversêÂ£o)  (a prova)
```

## As 5 estratêÂ©gias que sustentam tudo

Estas regras valem em todas as fases ê¢â¬â foram elas que fizeram o cliente-zero dar certo:

1. **Nenhuma fase fecha "no olho".** Todo critêÂ©rio de saêÂ­da êÂ© um comando executado com resultado real (curl com user-agent de bot, query no banco, flood de rate limit) ê¢â¬â nunca uma opiniêÂ£o.
2. **Nunca inventar dado do cliente.** Toda afirmaêÂ§êÂ£o vem de fonte real (site, cêÂ³digo, documento, conversa com o dono). Sem confirmaêÂ§êÂ£o ê¢â â marca `PENDENTE`, e o conteêÂºdo pêÂºblico filtra os PENDENTE.
3. **Medir antes de mexer.** Sem o baseline da F0, nenhum resultado posterior êÂ© demonstrêÂ¡vel ê¢â¬â e a demonstraêÂ§êÂ£o êÂ© o produto.
4. **Testar local antes de publicar** toda mudanêÂ§a de infraestrutura. No cliente-zero isso pegou 2 bugs que sêÂ³ apareceriam em produêÂ§êÂ£o (link errado no portal; rewrite vazando o domêÂ­nio da hospedagem).
5. **Nada de agente em produêÂ§êÂ£o sem aprovaêÂ§êÂ£o explêÂ­cita do cliente** (10 transcriêÂ§êÂµes revisadas antes do go-live; depois, toda mudanêÂ§a de prompt passa por golden set + aprovaêÂ§êÂ£o).

---

## Comece do zero (passo a passo)

### Passo 0 ê¢â¬â Prepare o terreno

```bash
git clone https://github.com/linnoff88-dev/aiv2026
cat aiv2026/playbook-aeo-geo.md     # leia ANTES de executar qualquer coisa
```

O que vocêÂª precisa ter: acesso ao domêÂ­nio/site do cliente (para proxy e robots.txt), 1ê¢â¬â2 h/semana do cliente para revisêÂ£o durante o catêÂ¡logo, um decisor para aprovar o agente, hospedagem estêÂ¡tica gratuita (GitHub Pages), um Postgres serverless (Supabase) e uma chave de LLM que **nunca** toca o navegador.

### Passo 1 ê¢â¬â Gere o seu plano war-game

Abra `case-ARCKHê/prompt-war-game-portugues.md`, troque os `[placeholders]` pelo projeto do cliente novo e rode numa IA capaz. O resultado êÂ© um plano no formato do `case-ARCKHê/plano-aiv.md` ê¢â¬â fases com suposiêÂ§êÂµes otimista/pessimista, modos de falha com correêÂ§êÂ£o e critêÂ©rios de saêÂ­da verificêÂ¡veis. **Planeje as barreiras antes de escrever uma linha de cêÂ³digo.**

### Passo 2 ê¢â¬â F0: meêÂ§a o baseline (2 dias)

1. Levante com o cliente ~20 perguntas **neutras** que o pêÂºblico-alvo faria a uma IA (sem citar a marca ê¢â¬â prompt enviesado invalida a mediêÂ§êÂ£o).
2. **Congele a bateria como v1** ê¢â¬â nunca altere depois; adiêÂ§êÂµes viram v2 medida em paralelo, senêÂ£o a comparaêÂ§êÂ£o mensal quebra.
3. Rode cada prompt **3êâ** em cada IA disponêÂ­vel (mede-se distribuiêÂ§êÂ£o, nêÂ£o foto).
4. Registre em CSV: data, ferramenta, prompt, execuêÂ§êÂ£o, cliente citado? (sim/nêÂ£o/parcial), concorrentes citados, **fontes citadas**, erros factuais.
5. Escreva o baseline: % de apariêÂ§êÂ£o por ferramenta, top concorrentes, top fontes, erros. As fontes que as IAs citam **no lugar** do cliente sêÂ£o o mapa de onde a autoridade dele precisa existir.

*No cliente-zero: 0% de apariêÂ§êÂ£o em 52 mediêÂ§êÂµes + colisêÂ£o de nome com êÂ³rgêÂ£o pêÂºblico homêÂ´nimo.*

### Passo 3 ê¢â¬â F1: escreva o catêÂ¡logo (~50 fichas, 1ê¢â¬â2 semanas)

Fichas Markdown + front matter YAML numa pasta versionada (`catalogo/`), por tipo: institucional, produtos/serviêÂ§os, FAQ (derivada da bateria F0 ê¢â¬â perguntas com demanda comprovada), portfêÂ³lio, cases. Campos obrigatêÂ³rios:

```yaml
slug, tipo, titulo, resumo, status, fonte, confianca, atualizado_em, relacionados
# regra dura: sem confirmaêÂ§êÂ£o ê¢â â confianca: PENDENTE (o validador rejeita publicar PENDENTE)
```

ExtraêÂ§êÂ£o em **lotes de 10** com revisêÂ£o do cliente por lote (a revisêÂ£o êÂ© o caminho crêÂ­tico ê¢â¬â nunca espere as 50; a F2 pode partir com 20 revisadas). Pergunte cedo: "o que vocêÂª vende de verdade? o que êÂ© gratuito?" ê¢â¬â o modelo de negêÂ³cio que o cliente descreve em conversa quase nunca estêÂ¡ documentado, e no cliente-zero mudou 3êâ durante a escrita.

### Passo 4 ê¢â¬â F2: publique para as IAs (1 semana + janela de indexaêÂ§êÂ£o)

1. **Gerador estêÂ¡tico prêÂ³prio** (catêÂ¡logo ê¢â â HTML, sem dependêÂªncias): resposta direta no 1êÂº parêÂ¡grafo, nêÂºmeros/datas/listas, JSON-LD por tipo (`Organization`, `Course`, `FAQPage`, `Person`, `Article`), `canonical` no domêÂ­nio do cliente, data de atualizaêÂ§êÂ£o visêÂ­vel, `sitemap.xml`, `robots.txt` e `api/*.json` (a "API" estêÂ¡tica que o agente consome).
2. **Hospedagem**: GitHub Pages num repo pêÂºblico dedicado (o repo do programa continua privado).
3. **Proxy no domêÂ­nio do cliente** (`dominio.com/conhecimento/*` ê¢â â Pages) ê¢â¬â a autoridade acumula no domêÂ­nio dele. ê¢Å¡Â ê¯Â¸Â Armadilha real: rewrites nativos de framework podem vazar o domêÂ­nio da hospedagem no redirect de barra final ê¢â¬â teste com build local + curl comparando headers **antes** de publicar.
4. **robots.txt** liberando explicitamente os bots de IA: `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Googlebot`, `Bingbot` ê¢â¬â e apontando o `Sitemap:`.
5. **Envie o sitemap ao Google e ao Bing** (ver seêÂ§êÂ£o "IndexaêÂ§êÂ£o" abaixo).

Gates (todos por comando): pêÂ¡ginas respondem 200 no domêÂ­nio do cliente com conteêÂºdo no HTML; `curl -A "<UA de cada bot>"` retorna 200; JSON-LD validado; sitemap acessêÂ­vel e enviado.

### Passo 5 ê¢â¬â F3: instale o agente (2ê¢â¬â3 semanas)

Arquitetura: widget vanilla JS em **shadow DOM** ê¢â â **Edge Function serverless** (a chave do modelo fica no servidor) ê¢â â LLM barato/rêÂ¡pido ê¢â â **Postgres** com as tabelas:

```
conversations   # sessêÂµes (token anêÂ´nimo)
messages        # histêÂ³rico por turno
leads           # capturas do agente
catalogo_fichas # o catêÂ¡logo dentro do banco (fonte do contexto do agente)
injection_flags # suspeitas de prompt injection (alimenta o loop F4)
```

DecisêÂµes que transferem para qualquer cliente: navegaêÂ§êÂ£o e captura = **tool use com schema fechado** (`navigate_to(rota)` com rota em enum ê¢â¬â o modelo nêÂ£o inventa URL; `capture_lead(...)`); **catêÂ¡logo como êÂºnica fonte** ("se nêÂ£o estêÂ¡ no catêÂ¡logo, diga que nêÂ£o estêÂ¡ registrado e ofereêÂ§a contato"); rate limit por IP+sessêÂ£o + `max_tokens` curto + limite de turnos; banco **dedicado** se o cliente jêÂ¡ tem infra de produêÂ§êÂ£o.

**O cêÂ©rebro: por que OpenRouter como padrêÂ£o.** A Edge Function nêÂ£o chama a API do provedor do modelo diretamente ê¢â¬â chama o [OpenRouter](https://openrouter.ai), que expêÂµe centenas de modelos atrêÂ¡s de **um êÂºnico endpoint no formato OpenAI** (`chat/completions`). As razêÂµes, na ordem que pesaram no cliente-zero:

1. **Um formato sêÂ³.** As APIs dos provedores divergem em detalhes traiêÂ§oeiros (autenticaêÂ§êÂ£o, onde vai o system prompt, `max_tokens` obrigatêÂ³rio ou nêÂ£o, formato de tool use, eventos de streaming). O plano original tinha uma tabela inteira de diferenêÂ§as OpenAIêâAnthropic para nêÂ£o portar cêÂ³digo êÂ s cegas ê¢â¬â o OpenRouter normaliza tudo pro formato OpenAI e essa tabela deixa de ser problema.
2. **Trocar de modelo = trocar uma string.** Se o modelo escolhido ficar caro, lento ou for descontinuado, muda-se o nome do modelo na config ê¢â¬â sem reescrever a integraêÂ§êÂ£o. Bom para testar alternativas no gate de qualidade.
3. **Dashboard de custo por requisiêÂ§êÂ£o/modelo** ê¢â¬â êÂ© onde se mede o gate "custo mêÂ©dio por conversa ê¢â°Â¤ teto acordado", sem instrumentaêÂ§êÂ£o prêÂ³pria.
4. **Uma chave sêÂ³, no servidor.** A chave do OpenRouter vive como secret da Edge Function; o navegador nunca a vêÂª.

Trade-off honesto: êÂ© um intermediêÂ¡rio (pequena latêÂªncia e margem sobre o preêÂ§o do modelo) e recursos nativos especêÂ­ficos de um provedor podem nêÂ£o estar disponêÂ­veis. Para chat de site com modelo barato, a simplicidade vence. *No cliente-zero: Claude Haiku via OpenRouter ê¢â¬â rêÂ¡pido e barato o suficiente para chat, bom o suficiente para seguir roteiro + tools.*

Gates antes do go-live (nenhum êÂ© opcional): demo E2E com lead **confirmado com query no banco**; suêÂ­te adversarial ê¢â°Â¥20 ataques contra a funêÂ§êÂ£o **publicada** (0 vazamentos, 0 aêÂ§êÂµes fora do schema); DevTools sem nenhuma chamada do navegador êÂ  API do modelo; rate limit comprovado com flood; custo por conversa ê¢â°Â¤ teto acordado; **cliente aprova 10 transcriêÂ§êÂµes**.

### Passo 6 ê¢â¬â F4: ligue o loop e prove o delta (contêÂ­nuo)

Instale os **4 sinais** antes de esperar trêÂ¡fego (pêÂ¡ginas novas costumam nascer sem analytics ê¢â¬â no cliente-zero, as pêÂ¡ginas atrêÂ¡s do proxy estêÂ¡tico escapavam do analytics do site e precisaram de contadores prêÂ³prios):

1. Visitas do site principal (o analytics que o cliente jêÂ¡ tem).
2. Visitas êÂ s pêÂ¡ginas de conhecimento (contador prêÂ³prio se o proxy escapar do analytics).
3. Uso do agente (as tabelas do Postgres).
4. **AI Share of Voice**: re-rode a bateria v1 mensalmente e calcule o delta contra o baseline ê¢â¬â este êÂ© o nêÂºmero do case.

Loop semanal (com ê¢â°Â¥20 conversas/semana; menos ê¢â â quinzenal): classificador marca injection/frustraêÂ§êÂ£o/perguntas sem ficha ê¢â â relatêÂ³rio de 10 linhas ê¢â â perguntas sem ficha viram fichas novas ê¢â â mudanêÂ§a de prompt sêÂ³ com golden set + aprovaêÂ§êÂ£o. Share of voice estagnado apêÂ³s 3 meses ê¢â â a alavanca vira **autoridade externa** (as fontes que as IAs citam no lugar do cliente).

---

## OperaêÂ§êÂ£o contêÂ­nua (depois que estêÂ¡ no ar)

Toda atualizaêÂ§êÂ£o de conteêÂºdo percorre **trêÂªs destinos**: o site pêÂºblico, o banco do agente e os buscadores. Esquecer qualquer um deles deixa uma superfêÂ­cie desatualizada.

### 1. Atualizar uma ficha ê¢â â republicar o site

```bash
# edite a ficha em catalogo/<tipo>/<slug>.md (com fonte real; sem confirmaêÂ§êÂ£o ê¢â â PENDENTE)
node scripts/gerar-site.mjs        # regenera conhecimento/ (HTML + JSON-LD + sitemap + api/*.json)
# copie a saêÂ­da para o clone do repo pêÂºblico do site e faêÂ§a push
# o deploy do Pages êÂ© automêÂ¡tico; o sitemap.xml sai com as novas datas de atualizaêÂ§êÂ£o
```

### 2. Atualizar o banco do agente

O agente responde a partir da tabela `catalogo_fichas` no Postgres ê¢â¬â **nêÂ£o** lêÂª os arquivos MD. Depois de mudar qualquer ficha:

```bash
node scripts/sync-catalogo-supabase.mjs   # catalogo/ ê¢â â tabela catalogo_fichas
```

Sem esse sync, o site diz uma coisa e o agente diz outra. Se a mudanêÂ§a foi no **prompt** do agente (nêÂ£o no catêÂ¡logo), o caminho êÂ© outro: golden set re-executado + aprovaêÂ§êÂ£o do cliente antes do deploy.

### 2b. Trocar o modelo (cêÂ©rebro) do agente

Uma das razêÂµes do OpenRouter como padrêÂ£o (ver F3): **trocar de modelo êÂ© trocar uma string** ê¢â¬â o secret `CHAT_MODEL_ID` da Edge Function. Mas nunca sem os gates de seguranêÂ§a. Um script de troca deve:

1. **Validar na OpenRouter** que o modelo existe **e suporta tool use** ê¢â¬â o agente depende de tools de schema fechado (`navigate_to`, `capture_lead`); um modelo sem tools quebra tudo. Abortar se nêÂ£o.
2. **Setar o secret** (`CHAT_MODEL_ID`) e registrar qual era o modelo anterior (para rollback).
3. **Smoke-testar** contra a funêÂ§êÂ£o publicada, com retry (o secret novo leva alguns segundos atêÂ© o runtime reiniciar).
4. **Re-rodar a suêÂ­te adversarial** contra o modelo novo ê¢â¬â o mesmo gate do go-live (ê¢â°Â¥20 ataques, 0 vazamentos, 0 aêÂ§êÂµes fora do schema). A decisêÂ£o final continua humana: revisar as transcriêÂ§êÂµes antes de aprovar.

No cliente-zero isso êÂ© `scripts/trocar-modelo.mjs` (ver `case-ARCKHê/o-que-foi-feito-aiv.md`): `node scripts/trocar-modelo.mjs <modelo>` faz os 4 passos; rollback êÂ© a mesma chamada com o modelo antigo. **Escolha do modelo**: um LLM barato e rêÂ¡pido com tool use disciplinado (o cliente-zero usa Claude Haiku); o dashboard da OpenRouter dêÂ¡ o custo real por conversa para comparar candidatos A/B antes de trocar.

### 3. IndexaêÂ§êÂ£o: como o `/conhecimento` êÂ© atualizado no Google e no Bing

**Setup inicial (uma vez):**
1. Verifique a propriedade do domêÂ­nio no [Google Search Console](https://search.google.com/search-console) e no [Bing Webmaster Tools](https://www.bing.com/webmasters) (verificaêÂ§êÂ£o por DNS ou meta tag).
2. Envie o sitemap: `https://dominio-do-cliente/conhecimento/sitemap.xml` em **Sitemaps ê¢â â Adicionar** (nos dois).
3. PeêÂ§a **indexaêÂ§êÂ£o manual** das ~20 pêÂ¡ginas estratêÂ©gicas (Search Console ê¢â â InspeêÂ§êÂ£o de URL ê¢â â Solicitar indexaêÂ§êÂ£o) ê¢â¬â acelera a primeira onda.

**A cada atualizaêÂ§êÂ£o de conteêÂºdo:**
- O `sitemap.xml` regenerado jêÂ¡ sai com o `lastmod` novo ê¢â¬â Google e Bing re-rastreiam sozinhos a partir dele; **nêÂ£o precisa reenviar o sitemap** a cada mudanêÂ§a.
- MudanêÂ§a importante numa pêÂ¡gina estratêÂ©gica ê¢â â vale pedir reindexaêÂ§êÂ£o manual daquela URL especêÂ­fica.

**O que esperar e verificar:**
- Janela de indexaêÂ§êÂ£o: **2ê¢â¬â6 semanas** para a primeira onda. NêÂ£o bloqueia as fases seguintes ê¢â¬â corre em paralelo.
- Gate verificêÂ¡vel: Search Console mostrando **ê¢â°Â¥10 pêÂ¡ginas indexadas** (relatêÂ³rio "PêÂ¡ginas").
- Teste mensal dos bots de IA (WAF/CDN pode passar a bloqueêÂ¡-los silenciosamente): `curl -A "OAI-SearchBot" https://dominio/conhecimento/` deve retornar 200 com HTML.
- Os bots de **IA** (OAI-SearchBot, ClaudeBot, PerplexityBot) nêÂ£o dependem do Search Console ê¢â¬â eles seguem o `robots.txt` e o sitemap direto. O Search Console/Bing cobrem Google AI Overviews/Gemini e Bing/Copilot, respectivamente.

---

## Resultado do cliente-zero (resumo)

- **Antes (F0):** 0% de apariêÂ§êÂ£o do ARCKHê em 52 mediêÂ§êÂµes de prompts neutros; colisêÂ£o de nome com êÂ³rgêÂ£o pêÂºblico homêÂ´nimo.
- **ConstruêÂ­do:** 54 fichas de catêÂ¡logo ê¢â â site indexêÂ¡vel em `ARCKHê AI/conhecimento/*` (JSON-LD, sitemap, bots de IA liberados e testados) ê¢â â agente de chat com gates de seguranêÂ§a comprovados (22 ataques, 0 vazamentos) ê¢â â 4 sinais de mediêÂ§êÂ£o instalados.
- **Depois:** re-mediêÂ§êÂ£o mensal em andamento (janela de indexaêÂ§êÂ£o de 2ê¢â¬â6 semanas a partir de 2026-07-10).

*Docs do cliente-zero copiados do repo privado do programa em 2026-07-10.*

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>