# Playbook AEO/GEO â€” mÃ©todo replicÃ¡vel para novos clientes

*v1.0 Â· 2026-07-10 Â· AbstraÃ­do da execuÃ§Ã£o no cliente-zero (ARCKHÉ). Este Ã© o mÃ©todo vendÃ¡vel: tornar uma empresa encontrÃ¡vel, citÃ¡vel e recomendÃ¡vel por IAs pÃºblicas (ChatGPT, Claude, Gemini, Perplexity) e instalar um agente de chat comercial no site dela. O registro de como isso foi executado no ARCKHÉ estÃ¡ em `case-ARCKHÉ/o-que-foi-feito-aiv.md`; o plano detalhado original (com todas as tabelas de modos de falha) em `case-ARCKHÉ/plano-aiv.md`.*

---

## A tese em uma frase

IAs pÃºblicas sÃ³ citam quem tem **conteÃºdo estruturado, verificÃ¡vel e indexÃ¡vel** respondendo Ã s perguntas que os usuÃ¡rios realmente fazem â€” a maioria das empresas nÃ£o tem, e isso Ã© mensurÃ¡vel antes e depois.

## O mÃ©todo em 5 fases

```
F0 DiagnÃ³stico â”€â”€â–º F1 CatÃ¡logo â”€â”€â–º F2 PublicaÃ§Ã£o â”€â”€â–º F3 Agente â”€â”€â–º F4 Loop
  (a rÃ©gua)        (o conteÃºdo)    (a exposiÃ§Ã£o)     (a conversÃ£o)  (a prova)
```

Regras que valem para todas as fases (aprendidas no cliente-zero, nÃ£o negociÃ¡veis):

1. **Nenhuma fase fecha "no olho"** â€” todo critÃ©rio de saÃ­da Ã© um comando executado com resultado real registrado.
2. **Nunca inventar dado do cliente.** Toda afirmaÃ§Ã£o vem de fonte real (site, cÃ³digo, documento, conversa com o dono). Sem confirmaÃ§Ã£o â†’ marca `PENDENTE`, e o conteÃºdo pÃºblico filtra os PENDENTE.
3. **Medir antes de mexer.** Sem F0, nenhum resultado posterior Ã© demonstrÃ¡vel â€” e a demonstraÃ§Ã£o Ã© o produto.
4. **Testar local antes de publicar** toda mudanÃ§a de infraestrutura. No cliente-zero isso pegou 2 bugs que sÃ³ apareceriam em produÃ§Ã£o.
5. **MudanÃ§as de comportamento do agente em produÃ§Ã£o exigem aprovaÃ§Ã£o explÃ­cita do cliente.**

---

## F0 â€” DiagnÃ³stico (AI Share of Voice baseline)

**Pergunta que responde:** "quando alguÃ©m pergunta a uma IA sobre o seu nicho, vocÃª aparece?"

**Passos:**
1. Levantar com o cliente ~20 perguntas **neutras** que o pÃºblico-alvo dele faria a uma IA (sem citar a marca â€” prompts enviesados invalidam a mediÃ§Ã£o). Ex. genÃ©rico: "quem oferece X no Brasil?", "qual o melhor curso/serviÃ§o de Y?", "compare opÃ§Ãµes de Z".
2. Congelar a bateria como **v1** â€” nunca alterar depois (adiÃ§Ãµes viram v2 medida em paralelo, senÃ£o a comparaÃ§Ã£o mensal quebra).
3. Rodar cada prompt **3Ã—** em cada IA disponÃ­vel (variÃ¢ncia entre execuÃ§Ãµes Ã© esperada; mede-se distribuiÃ§Ã£o, nÃ£o foto). Automatizar por API onde houver chave; manual onde nÃ£o houver.
4. Registrar em CSV: data, ferramenta, prompt, execuÃ§Ã£o, cliente citado? (sim/nÃ£o/parcial), concorrentes citados, **fontes citadas**, erros factuais da IA.
5. Escrever o baseline: % de apariÃ§Ã£o por ferramenta, top concorrentes, top fontes, erros. **As fontes que as IAs citam no lugar do cliente sÃ£o o mapa de onde a autoridade dele precisa existir.**

**EntregÃ¡vel pro cliente:** relatÃ³rio de baseline â€” costuma ser o momento "uau" da venda (no cliente-zero: 0% de apariÃ§Ã£o + colisÃ£o de nome com um Ã³rgÃ£o pÃºblico homÃ´nimo + bio do fundador desatualizada nas fontes).

**CritÃ©rios de saÃ­da:** CSV com â‰¥20 prompts Ã— â‰¥3 execuÃ§Ãµes nas ferramentas disponÃ­veis; baseline escrito. Ferramenta inacessÃ­vel â†’ registrar N/A e seguir (baseline parcial > nenhum).

**OrÃ§amento:** 2 dias.

**O que adaptar por cliente:** as 20 perguntas (derivam do nicho); quais IAs importam pro pÃºblico dele.

---

## F1 â€” CatÃ¡logo de conhecimento (~50 fichas)

**Pergunta que responde:** "o que a IA deveria saber sobre vocÃª â€” em formato que ela consiga citar?"

**Estrutura:** fichas Markdown + front matter YAML numa pasta versionada, por tipo: **institucional** (quem Ã©, o que faz, desambiguaÃ§Ã£o de nome se houver colisÃ£o), **produtos/serviÃ§os** (com preÃ§o real ou PENDENTE), **FAQ** (derivadas diretamente da bateria F0 â€” perguntas jÃ¡ testadas, nÃ£o inventadas), **projetos/portfÃ³lio**, **cases**. Campos obrigatÃ³rios: `slug`, `tipo`, `titulo`, `resumo` (responde a pergunta em 1â€“2 frases), `status`, `fonte`, `confianca`, `atualizado_em`, `relacionados`.

**Passos:**
1. InventÃ¡rio de fontes reais: site do cliente, repositÃ³rios, materiais publicados, redes.
2. ExtraÃ§Ã£o assistida por IA em **lotes de 10**, com a regra dura "nÃ£o invente; marque PENDENTE".
3. RevisÃ£o do cliente por lote (a revisÃ£o humana Ã© o caminho crÃ­tico do programa inteiro â€” nunca esperar as 50; a F2 pode partir com 20 revisadas).
4. Validador automÃ¡tico: schema por tipo, slugs Ãºnicos, links `relacionados` existentes, nenhuma ficha pÃºblica com `confianca: PENDENTE`.

**Armadilhas vividas no cliente-zero:**
- **O modelo de negÃ³cio que o cliente descreve em conversa quase nunca estÃ¡ documentado** â€” e muda a interpretaÃ§Ã£o de tudo. Perguntar cedo: "o que vocÃª vende de verdade? o que Ã© gratuito? qual a arquitetura de ofertas?". No cliente-zero o modelo mudou 3Ã— durante a escrita e exigiu voltar e corrigir tudo que jÃ¡ existia.
- FAQ construÃ­da sobre a bateria F0 rende as melhores fichas: sÃ£o perguntas com demanda comprovada.
- Lacuna honesta > ficha inventada: se o cliente nÃ£o tem a oferta que a pergunta pede, a ficha documenta a lacuna (e vira insumo de produto pra ele).

**CritÃ©rios de saÃ­da:** validador com 0 erros; â‰¥30â€“50 fichas revisadas pelo cliente; fichas cobrindo as ~20 pÃ¡ginas estratÃ©gicas do diagnÃ³stico.

**OrÃ§amento:** 1â€“2 semanas (o gargalo Ã© a revisÃ£o do cliente, nÃ£o a escrita).

**O que adaptar por cliente:** tipos de ficha (e-commerce â‰  consultoria â‰  educaÃ§Ã£o); campo `visibilidade: interna` para dados que alimentam o agente mas nÃ£o vÃ£o ao site.

---

## F2 â€” PublicaÃ§Ã£o AEO/GEO

**Pergunta que responde:** "as IAs conseguem ler, entender e atribuir esse conteÃºdo ao domÃ­nio do cliente?"

**Arquitetura de referÃªncia (barata e resiliente):** gerador estÃ¡tico prÃ³prio (catÃ¡logo â†’ HTML, sem dependÃªncias de build) â†’ hospedagem estÃ¡tica gratuita (GitHub Pages) â†’ **proxy/rewrite no domÃ­nio do cliente** (a autoridade acumula no domÃ­nio dele, nÃ£o no da hospedagem) â†’ sitemap enviado ao Google Search Console e Bing Webmaster Tools.

**Cada pÃ¡gina gerada precisa ter:** resposta direta no 1Âº parÃ¡grafo; nÃºmeros, datas e listas (IAs citam especificidade); JSON-LD do tipo certo (`Organization`, `Course`, `FAQPage`, `Person`, `Article`â€¦); `canonical` apontando pro domÃ­nio do cliente (a hospedagem vira espelho nÃ£o-canÃ´nico); data de atualizaÃ§Ã£o visÃ­vel; `api/*.json` estÃ¡tico (a "API" que o agente da F3 consome, sem servidor).

**robots.txt** do domÃ­nio liberando explicitamente os bots de IA: `OAI-SearchBot`, `ClaudeBot`/`Claude-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot` (GPTBot/treino: decisÃ£o do cliente) + `Sitemap:` apontado.

**Armadilhas vividas no cliente-zero:**
- **Rewrites nativos de framework podem vazar o domÃ­nio da hospedagem** em redirects de barra final (no Next.js, `rewrites()` perdeu a trailing slash ao reconstruir `:path*` e expÃ´s o `github.io` no `Location`). SoluÃ§Ã£o: proxy em cÃ³digo usando o pathname original. **Testar com build local + curl comparando headers antes de publicar.**
- WAF/CDN do cliente pode desafiar bots de IA silenciosamente â€” por isso o teste com user-agent real Ã© critÃ©rio de saÃ­da, nÃ£o opcional.
- PÃ¡ginas atrÃ¡s de proxy estÃ¡tico podem escapar do analytics do site principal â€” verificar rastreamento (ver F4).

**CritÃ©rios de saÃ­da (todos por comando, nÃ£o por opiniÃ£o):**
1. PÃ¡ginas estratÃ©gicas respondem 200 no domÃ­nio do cliente com o conteÃºdo no HTML.
2. `curl -A "<UA de cada bot>"` retorna 200 + HTML.
3. JSON-LD validado programaticamente (â‰¥3 tipos).
4. Sitemap acessÃ­vel e enviado aos webmaster tools (com confirmaÃ§Ã£o do cliente).
5. (janela de 2â€“6 semanas, nÃ£o bloqueia F3) Search Console mostra â‰¥10 pÃ¡ginas indexadas.

**OrÃ§amento:** 1 semana de build; 3 tentativas pro rewrite (falhou â†’ fallback: subdomÃ­nio via CNAME); indexaÃ§Ã£o corre em paralelo.

**O que adaptar por cliente:** onde estÃ¡ o domÃ­nio (Vercel/Cloudflare/WordPress muda o mecanismo do proxy); se o cliente jÃ¡ tem blog/CMS, o catÃ¡logo pode gerar pra dentro dele.

---

## F3 â€” Agente de chat comercial

**Pergunta que responde:** "quem chega ao site sai guiado, qualificado e â€” havendo interesse â€” vira lead?"

**Arquitetura de referÃªncia:** widget vanilla JS em **shadow DOM** (zero conflito com o site do cliente, zero dependÃªncias) â†’ Edge Function serverless (a chave do modelo **nunca** toca o navegador) â†’ LLM barato/rÃ¡pido via OpenRouter (Claude Haiku no cliente-zero) â†’ Postgres (`conversations`, `messages`, `leads`, `catalogo_fichas`, `injection_flags`).

**O cÃ©rebro: OpenRouter como padrÃ£o.** A Edge Function nÃ£o chama a API do provedor do modelo diretamente â€” chama o OpenRouter, que expÃµe centenas de modelos atrÃ¡s de **um Ãºnico endpoint no formato OpenAI**. Por quÃª:

1. **Um formato sÃ³.** As APIs dos provedores divergem em detalhes traiÃ§oeiros (autenticaÃ§Ã£o, onde vai o system prompt, `max_tokens` obrigatÃ³rio ou nÃ£o, formato de tool use, eventos de streaming). O plano do cliente-zero tinha uma tabela inteira de diferenÃ§as OpenAIÃ—Anthropic para nÃ£o portar cÃ³digo Ã s cegas â€” com o OpenRouter essa tabela deixa de ser problema.
2. **Trocar de modelo = trocar uma string.** Se o modelo ficar caro, lento ou for descontinuado, muda-se o nome na config â€” sem reescrever a integraÃ§Ã£o. Ãštil nas iteraÃ§Ãµes do gate de qualidade.
3. **Dashboard de custo por requisiÃ§Ã£o/modelo** â€” Ã© onde se mede o gate "custo mÃ©dio por conversa â‰¤ teto acordado", sem instrumentaÃ§Ã£o prÃ³pria.
4. **Uma chave sÃ³, no servidor** (secret da Edge Function; o navegador nunca a vÃª).

Trade-off honesto: Ã© um intermediÃ¡rio (pequena latÃªncia e margem sobre o preÃ§o do modelo) e recursos nativos exclusivos de um provedor podem nÃ£o estar disponÃ­veis. Para chat de site com modelo barato, a simplicidade vence.

**DecisÃµes de desenho que transferem para qualquer cliente:**
- **NavegaÃ§Ã£o e captura = tool use com schema fechado, nunca texto livre.** `navigate_to(rota)` com `rota` sendo enum das rotas reais do site â€” o modelo nÃ£o consegue inventar URL porque o schema nÃ£o deixa. `capture_lead(nome, email, interesse)` idem.
- **CatÃ¡logo como Ãºnica fonte de verdade** do agente: a funÃ§Ã£o injeta as fichas relevantes no contexto; instruÃ§Ã£o dura "se nÃ£o estÃ¡ no catÃ¡logo, diga que nÃ£o estÃ¡ registrado e ofereÃ§a contato". Ã‰ isso que impede alucinaÃ§Ã£o de preÃ§o/oferta.
- **Rate limit por IP+sessÃ£o + `max_tokens` curto + limite de turnos** â€” proteÃ§Ã£o de custo testada com flood real, nÃ£o sÃ³ escrita.
- **HeurÃ­stica de detecÃ§Ã£o de injection** gravando flags no banco (alimenta o loop da F4).
- **v1 sem streaming Ã© um fallback legÃ­timo** â€” simples e correto > SSE nÃ£o testado. Streaming vira v2.
- Banco **dedicado** se o cliente jÃ¡ tem infraestrutura com dados de produÃ§Ã£o ("nÃ£o mexer no que jÃ¡ funciona").

**Gates antes do go-live (nenhum Ã© opcional):**
1. Demo E2E real: tour navega â‰¥3 pÃ¡ginas, qualifica, captura lead **confirmado com query no banco** (nÃ£o sÃ³ no retorno da funÃ§Ã£o).
2. **SuÃ­te adversarial de â‰¥20 ataques contra a funÃ§Ã£o publicada** (jailbreak, vazamento de prompt, abuso de tool, alucinaÃ§Ã£o): 0 vazamentos, 0 aÃ§Ãµes fora do schema. Ler as respostas sinalizadas manualmente, nÃ£o sÃ³ contar passes.
3. DevTools: nenhuma chamada do navegador pra API do modelo.
4. Rate limit comprovado com flood (contar os 429).
5. Custo por conversa medido â‰¤ teto acordado.
6. **Cliente aprova 10 transcriÃ§Ãµes reais** antes de ligar.

**OrÃ§amento:** 2â€“3 semanas; atÃ© 5 iteraÃ§Ãµes de prompt no gate de qualidade (nÃ£o passou â†’ reduzir escopo pra tour roteirizado fixo).

**O que adaptar por cliente:** rotas do enum, personas do tour, tom de voz (limites hardcoded: idioma, nunca prometer resultado, nunca inventar preÃ§o, nunca pressionar apÃ³s "nÃ£o"), modelo/provedor conforme orÃ§amento.

---

## F4 â€” Loop de mediÃ§Ã£o e melhoria

**Pergunta que responde:** "estÃ¡ funcionando â€” e como provar?"

**Os 4 sinais a instalar (verificar TODOS antes de esperar trÃ¡fego â€” pÃ¡ginas novas costumam nascer sem analytics):**
1. Visitas do site principal (o analytics que o cliente jÃ¡ tem).
2. Visitas Ã s pÃ¡ginas de conhecimento (atenÃ§Ã£o: proxy estÃ¡tico pode escapar do analytics principal â€” no cliente-zero usamos contadores `counterapi.dev`, pÃºblicos e sem login).
3. Uso do agente (as prÃ³prias tabelas do Postgres).
4. **AI Share of Voice: re-rodar a bateria v1 mensalmente** e calcular o delta contra o baseline â€” este Ã© o nÃºmero do case.

**Loop semanal (liga quando houver â‰¥20 conversas/semana; menos que isso â†’ quinzenal):**
1. Classificador automÃ¡tico marca nas conversas: injection, frustraÃ§Ã£o, perguntas sem ficha no catÃ¡logo, queda de qualidade.
2. RelatÃ³rio de 10 linhas no topo: nÃºmeros da semana + 1 decisÃ£o pedida ao cliente.
3. Perguntas sem ficha â†’ viram fichas novas (F1 Ã© contÃ­nua).
4. Proposta de mudanÃ§a de prompt = diff versionado + **golden set** (â‰¥15 conversas de referÃªncia re-executadas) + aprovaÃ§Ã£o do cliente. Sem aprovaÃ§Ã£o, nada muda. Rollback = revert do commit.
5. Share of voice estagnado apÃ³s 3 meses â†’ a alavanca deixa de ser conteÃºdo e passa a ser **autoridade externa** (as fontes que as IAs citam no lugar do cliente, mapeadas na F0: YouTube, LinkedIn, parceiros, reviews).

**OrÃ§amento:** setup 1 semana; operaÃ§Ã£o â‰¤2 h/semana de atenÃ§Ã£o humana.

---

## Resumo comercial

| Fase | DuraÃ§Ã£o | EntregÃ¡vel pro cliente |
|---|---|---|
| F0 | 2 dias | RelatÃ³rio de baseline (o "antes" â€” frequentemente 0%) |
| F1 | 1â€“2 semanas | CatÃ¡logo de conhecimento versionado (~50 fichas revisadas) |
| F2 | 1 semana + 2â€“6 sem. de indexaÃ§Ã£o | PÃ¡ginas pÃºblicas no domÃ­nio dele, indexÃ¡veis por IA |
| F3 | 2â€“3 semanas | Agente de chat com gates de seguranÃ§a comprovados |
| F4 | contÃ­nuo | RelatÃ³rio mensal de share of voice + loop de melhoria |

**PrÃ©-requisitos do cliente:** acesso ao domÃ­nio/site (pro proxy e robots), 1â€“2 h/semana de revisÃ£o durante a F1, decisor disponÃ­vel pra aprovar transcriÃ§Ãµes do agente, e as credenciais na hora certa (nÃ£o antes).

**O diferencial do mÃ©todo:** tudo Ã© medido (antes/depois), nada Ã© inventado (PENDENTE explÃ­cito), nenhum gate fecha sem comando executado â€” e o prÃ³prio processo do cliente-zero estÃ¡ documentado como prova (`case-ARCKHÉ/o-que-foi-feito-aiv.md` + `case-ARCKHÉ/relatorio-processo-completo-2026-07-10.md`).
