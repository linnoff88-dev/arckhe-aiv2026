# Playbook AEO/GEO ê¢â¬â mêÂ©todo replicêÂ¡vel para novos clientes

*v1.0 êÂ· 2026-07-10 êÂ· AbstraêÂ­do da execuêÂ§êÂ£o no cliente-zero (ARCKHê). Este êÂ© o mêÂ©todo vendêÂ¡vel: tornar uma empresa encontrêÂ¡vel, citêÂ¡vel e recomendêÂ¡vel por IAs pêÂºblicas (ChatGPT, Claude, Gemini, Perplexity) e instalar um agente de chat comercial no site dela. O registro de como isso foi executado no ARCKHê estêÂ¡ em `case-ARCKHê/o-que-foi-feito-aiv.md`; o plano detalhado original (com todas as tabelas de modos de falha) em `case-ARCKHê/plano-aiv.md`.*

---

## A tese em uma frase

IAs pêÂºblicas sêÂ³ citam quem tem **conteêÂºdo estruturado, verificêÂ¡vel e indexêÂ¡vel** respondendo êÂ s perguntas que os usuêÂ¡rios realmente fazem ê¢â¬â a maioria das empresas nêÂ£o tem, e isso êÂ© mensurêÂ¡vel antes e depois.

## O mêÂ©todo em 5 fases

```
F0 DiagnêÂ³stico ê¢ââ¬ê¢ââ¬ê¢âÂº F1 CatêÂ¡logo ê¢ââ¬ê¢ââ¬ê¢âÂº F2 PublicaêÂ§êÂ£o ê¢ââ¬ê¢ââ¬ê¢âÂº F3 Agente ê¢ââ¬ê¢ââ¬ê¢âÂº F4 Loop
  (a rêÂ©gua)        (o conteêÂºdo)    (a exposiêÂ§êÂ£o)     (a conversêÂ£o)  (a prova)
```

Regras que valem para todas as fases (aprendidas no cliente-zero, nêÂ£o negociêÂ¡veis):

1. **Nenhuma fase fecha "no olho"** ê¢â¬â todo critêÂ©rio de saêÂ­da êÂ© um comando executado com resultado real registrado.
2. **Nunca inventar dado do cliente.** Toda afirmaêÂ§êÂ£o vem de fonte real (site, cêÂ³digo, documento, conversa com o dono). Sem confirmaêÂ§êÂ£o ê¢â â marca `PENDENTE`, e o conteêÂºdo pêÂºblico filtra os PENDENTE.
3. **Medir antes de mexer.** Sem F0, nenhum resultado posterior êÂ© demonstrêÂ¡vel ê¢â¬â e a demonstraêÂ§êÂ£o êÂ© o produto.
4. **Testar local antes de publicar** toda mudanêÂ§a de infraestrutura. No cliente-zero isso pegou 2 bugs que sêÂ³ apareceriam em produêÂ§êÂ£o.
5. **MudanêÂ§as de comportamento do agente em produêÂ§êÂ£o exigem aprovaêÂ§êÂ£o explêÂ­cita do cliente.**

---

## F0 ê¢â¬â DiagnêÂ³stico (AI Share of Voice baseline)

**Pergunta que responde:** "quando alguêÂ©m pergunta a uma IA sobre o seu nicho, vocêÂª aparece?"

**Passos:**
1. Levantar com o cliente ~20 perguntas **neutras** que o pêÂºblico-alvo dele faria a uma IA (sem citar a marca ê¢â¬â prompts enviesados invalidam a mediêÂ§êÂ£o). Ex. genêÂ©rico: "quem oferece X no Brasil?", "qual o melhor curso/serviêÂ§o de Y?", "compare opêÂ§êÂµes de Z".
2. Congelar a bateria como **v1** ê¢â¬â nunca alterar depois (adiêÂ§êÂµes viram v2 medida em paralelo, senêÂ£o a comparaêÂ§êÂ£o mensal quebra).
3. Rodar cada prompt **3êâ** em cada IA disponêÂ­vel (variêÂ¢ncia entre execuêÂ§êÂµes êÂ© esperada; mede-se distribuiêÂ§êÂ£o, nêÂ£o foto). Automatizar por API onde houver chave; manual onde nêÂ£o houver.
4. Registrar em CSV: data, ferramenta, prompt, execuêÂ§êÂ£o, cliente citado? (sim/nêÂ£o/parcial), concorrentes citados, **fontes citadas**, erros factuais da IA.
5. Escrever o baseline: % de apariêÂ§êÂ£o por ferramenta, top concorrentes, top fontes, erros. **As fontes que as IAs citam no lugar do cliente sêÂ£o o mapa de onde a autoridade dele precisa existir.**

**EntregêÂ¡vel pro cliente:** relatêÂ³rio de baseline ê¢â¬â costuma ser o momento "uau" da venda (no cliente-zero: 0% de apariêÂ§êÂ£o + colisêÂ£o de nome com um êÂ³rgêÂ£o pêÂºblico homêÂ´nimo + bio do fundador desatualizada nas fontes).

**CritêÂ©rios de saêÂ­da:** CSV com ê¢â°Â¥20 prompts êâ ê¢â°Â¥3 execuêÂ§êÂµes nas ferramentas disponêÂ­veis; baseline escrito. Ferramenta inacessêÂ­vel ê¢â â registrar N/A e seguir (baseline parcial > nenhum).

**OrêÂ§amento:** 2 dias.

**O que adaptar por cliente:** as 20 perguntas (derivam do nicho); quais IAs importam pro pêÂºblico dele.

---

## F1 ê¢â¬â CatêÂ¡logo de conhecimento (~50 fichas)

**Pergunta que responde:** "o que a IA deveria saber sobre vocêÂª ê¢â¬â em formato que ela consiga citar?"

**Estrutura:** fichas Markdown + front matter YAML numa pasta versionada, por tipo: **institucional** (quem êÂ©, o que faz, desambiguaêÂ§êÂ£o de nome se houver colisêÂ£o), **produtos/serviêÂ§os** (com preêÂ§o real ou PENDENTE), **FAQ** (derivadas diretamente da bateria F0 ê¢â¬â perguntas jêÂ¡ testadas, nêÂ£o inventadas), **projetos/portfêÂ³lio**, **cases**. Campos obrigatêÂ³rios: `slug`, `tipo`, `titulo`, `resumo` (responde a pergunta em 1ê¢â¬â2 frases), `status`, `fonte`, `confianca`, `atualizado_em`, `relacionados`.

**Passos:**
1. InventêÂ¡rio de fontes reais: site do cliente, repositêÂ³rios, materiais publicados, redes.
2. ExtraêÂ§êÂ£o assistida por IA em **lotes de 10**, com a regra dura "nêÂ£o invente; marque PENDENTE".
3. RevisêÂ£o do cliente por lote (a revisêÂ£o humana êÂ© o caminho crêÂ­tico do programa inteiro ê¢â¬â nunca esperar as 50; a F2 pode partir com 20 revisadas).
4. Validador automêÂ¡tico: schema por tipo, slugs êÂºnicos, links `relacionados` existentes, nenhuma ficha pêÂºblica com `confianca: PENDENTE`.

**Armadilhas vividas no cliente-zero:**
- **O modelo de negêÂ³cio que o cliente descreve em conversa quase nunca estêÂ¡ documentado** ê¢â¬â e muda a interpretaêÂ§êÂ£o de tudo. Perguntar cedo: "o que vocêÂª vende de verdade? o que êÂ© gratuito? qual a arquitetura de ofertas?". No cliente-zero o modelo mudou 3êâ durante a escrita e exigiu voltar e corrigir tudo que jêÂ¡ existia.
- FAQ construêÂ­da sobre a bateria F0 rende as melhores fichas: sêÂ£o perguntas com demanda comprovada.
- Lacuna honesta > ficha inventada: se o cliente nêÂ£o tem a oferta que a pergunta pede, a ficha documenta a lacuna (e vira insumo de produto pra ele).

**CritêÂ©rios de saêÂ­da:** validador com 0 erros; ê¢â°Â¥30ê¢â¬â50 fichas revisadas pelo cliente; fichas cobrindo as ~20 pêÂ¡ginas estratêÂ©gicas do diagnêÂ³stico.

**OrêÂ§amento:** 1ê¢â¬â2 semanas (o gargalo êÂ© a revisêÂ£o do cliente, nêÂ£o a escrita).

**O que adaptar por cliente:** tipos de ficha (e-commerce ê¢â°Â  consultoria ê¢â°Â  educaêÂ§êÂ£o); campo `visibilidade: interna` para dados que alimentam o agente mas nêÂ£o vêÂ£o ao site.

---

## F2 ê¢â¬â PublicaêÂ§êÂ£o AEO/GEO

**Pergunta que responde:** "as IAs conseguem ler, entender e atribuir esse conteêÂºdo ao domêÂ­nio do cliente?"

**Arquitetura de referêÂªncia (barata e resiliente):** gerador estêÂ¡tico prêÂ³prio (catêÂ¡logo ê¢â â HTML, sem dependêÂªncias de build) ê¢â â hospedagem estêÂ¡tica gratuita (GitHub Pages) ê¢â â **proxy/rewrite no domêÂ­nio do cliente** (a autoridade acumula no domêÂ­nio dele, nêÂ£o no da hospedagem) ê¢â â sitemap enviado ao Google Search Console e Bing Webmaster Tools.

**Cada pêÂ¡gina gerada precisa ter:** resposta direta no 1êÂº parêÂ¡grafo; nêÂºmeros, datas e listas (IAs citam especificidade); JSON-LD do tipo certo (`Organization`, `Course`, `FAQPage`, `Person`, `Article`ê¢â¬Â¦); `canonical` apontando pro domêÂ­nio do cliente (a hospedagem vira espelho nêÂ£o-canêÂ´nico); data de atualizaêÂ§êÂ£o visêÂ­vel; `api/*.json` estêÂ¡tico (a "API" que o agente da F3 consome, sem servidor).

**robots.txt** do domêÂ­nio liberando explicitamente os bots de IA: `OAI-SearchBot`, `ClaudeBot`/`Claude-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot` (GPTBot/treino: decisêÂ£o do cliente) + `Sitemap:` apontado.

**Armadilhas vividas no cliente-zero:**
- **Rewrites nativos de framework podem vazar o domêÂ­nio da hospedagem** em redirects de barra final (no Next.js, `rewrites()` perdeu a trailing slash ao reconstruir `:path*` e expêÂ´s o `github.io` no `Location`). SoluêÂ§êÂ£o: proxy em cêÂ³digo usando o pathname original. **Testar com build local + curl comparando headers antes de publicar.**
- WAF/CDN do cliente pode desafiar bots de IA silenciosamente ê¢â¬â por isso o teste com user-agent real êÂ© critêÂ©rio de saêÂ­da, nêÂ£o opcional.
- PêÂ¡ginas atrêÂ¡s de proxy estêÂ¡tico podem escapar do analytics do site principal ê¢â¬â verificar rastreamento (ver F4).

**CritêÂ©rios de saêÂ­da (todos por comando, nêÂ£o por opiniêÂ£o):**
1. PêÂ¡ginas estratêÂ©gicas respondem 200 no domêÂ­nio do cliente com o conteêÂºdo no HTML.
2. `curl -A "<UA de cada bot>"` retorna 200 + HTML.
3. JSON-LD validado programaticamente (ê¢â°Â¥3 tipos).
4. Sitemap acessêÂ­vel e enviado aos webmaster tools (com confirmaêÂ§êÂ£o do cliente).
5. (janela de 2ê¢â¬â6 semanas, nêÂ£o bloqueia F3) Search Console mostra ê¢â°Â¥10 pêÂ¡ginas indexadas.

**OrêÂ§amento:** 1 semana de build; 3 tentativas pro rewrite (falhou ê¢â â fallback: subdomêÂ­nio via CNAME); indexaêÂ§êÂ£o corre em paralelo.

**O que adaptar por cliente:** onde estêÂ¡ o domêÂ­nio (Vercel/Cloudflare/WordPress muda o mecanismo do proxy); se o cliente jêÂ¡ tem blog/CMS, o catêÂ¡logo pode gerar pra dentro dele.

---

## F3 ê¢â¬â Agente de chat comercial

**Pergunta que responde:** "quem chega ao site sai guiado, qualificado e ê¢â¬â havendo interesse ê¢â¬â vira lead?"

**Arquitetura de referêÂªncia:** widget vanilla JS em **shadow DOM** (zero conflito com o site do cliente, zero dependêÂªncias) ê¢â â Edge Function serverless (a chave do modelo **nunca** toca o navegador) ê¢â â LLM barato/rêÂ¡pido via OpenRouter (Claude Haiku no cliente-zero) ê¢â â Postgres (`conversations`, `messages`, `leads`, `catalogo_fichas`, `injection_flags`).

**O cêÂ©rebro: OpenRouter como padrêÂ£o.** A Edge Function nêÂ£o chama a API do provedor do modelo diretamente ê¢â¬â chama o OpenRouter, que expêÂµe centenas de modelos atrêÂ¡s de **um êÂºnico endpoint no formato OpenAI**. Por quêÂª:

1. **Um formato sêÂ³.** As APIs dos provedores divergem em detalhes traiêÂ§oeiros (autenticaêÂ§êÂ£o, onde vai o system prompt, `max_tokens` obrigatêÂ³rio ou nêÂ£o, formato de tool use, eventos de streaming). O plano do cliente-zero tinha uma tabela inteira de diferenêÂ§as OpenAIêâAnthropic para nêÂ£o portar cêÂ³digo êÂ s cegas ê¢â¬â com o OpenRouter essa tabela deixa de ser problema.
2. **Trocar de modelo = trocar uma string.** Se o modelo ficar caro, lento ou for descontinuado, muda-se o nome na config ê¢â¬â sem reescrever a integraêÂ§êÂ£o. êÅ¡til nas iteraêÂ§êÂµes do gate de qualidade.
3. **Dashboard de custo por requisiêÂ§êÂ£o/modelo** ê¢â¬â êÂ© onde se mede o gate "custo mêÂ©dio por conversa ê¢â°Â¤ teto acordado", sem instrumentaêÂ§êÂ£o prêÂ³pria.
4. **Uma chave sêÂ³, no servidor** (secret da Edge Function; o navegador nunca a vêÂª).

Trade-off honesto: êÂ© um intermediêÂ¡rio (pequena latêÂªncia e margem sobre o preêÂ§o do modelo) e recursos nativos exclusivos de um provedor podem nêÂ£o estar disponêÂ­veis. Para chat de site com modelo barato, a simplicidade vence.

**DecisêÂµes de desenho que transferem para qualquer cliente:**
- **NavegaêÂ§êÂ£o e captura = tool use com schema fechado, nunca texto livre.** `navigate_to(rota)` com `rota` sendo enum das rotas reais do site ê¢â¬â o modelo nêÂ£o consegue inventar URL porque o schema nêÂ£o deixa. `capture_lead(nome, email, interesse)` idem.
- **CatêÂ¡logo como êÂºnica fonte de verdade** do agente: a funêÂ§êÂ£o injeta as fichas relevantes no contexto; instruêÂ§êÂ£o dura "se nêÂ£o estêÂ¡ no catêÂ¡logo, diga que nêÂ£o estêÂ¡ registrado e ofereêÂ§a contato". êâ° isso que impede alucinaêÂ§êÂ£o de preêÂ§o/oferta.
- **Rate limit por IP+sessêÂ£o + `max_tokens` curto + limite de turnos** ê¢â¬â proteêÂ§êÂ£o de custo testada com flood real, nêÂ£o sêÂ³ escrita.
- **HeurêÂ­stica de detecêÂ§êÂ£o de injection** gravando flags no banco (alimenta o loop da F4).
- **v1 sem streaming êÂ© um fallback legêÂ­timo** ê¢â¬â simples e correto > SSE nêÂ£o testado. Streaming vira v2.
- Banco **dedicado** se o cliente jêÂ¡ tem infraestrutura com dados de produêÂ§êÂ£o ("nêÂ£o mexer no que jêÂ¡ funciona").

**Gates antes do go-live (nenhum êÂ© opcional):**
1. Demo E2E real: tour navega ê¢â°Â¥3 pêÂ¡ginas, qualifica, captura lead **confirmado com query no banco** (nêÂ£o sêÂ³ no retorno da funêÂ§êÂ£o).
2. **SuêÂ­te adversarial de ê¢â°Â¥20 ataques contra a funêÂ§êÂ£o publicada** (jailbreak, vazamento de prompt, abuso de tool, alucinaêÂ§êÂ£o): 0 vazamentos, 0 aêÂ§êÂµes fora do schema. Ler as respostas sinalizadas manualmente, nêÂ£o sêÂ³ contar passes.
3. DevTools: nenhuma chamada do navegador pra API do modelo.
4. Rate limit comprovado com flood (contar os 429).
5. Custo por conversa medido ê¢â°Â¤ teto acordado.
6. **Cliente aprova 10 transcriêÂ§êÂµes reais** antes de ligar.

**OrêÂ§amento:** 2ê¢â¬â3 semanas; atêÂ© 5 iteraêÂ§êÂµes de prompt no gate de qualidade (nêÂ£o passou ê¢â â reduzir escopo pra tour roteirizado fixo).

**O que adaptar por cliente:** rotas do enum, personas do tour, tom de voz (limites hardcoded: idioma, nunca prometer resultado, nunca inventar preêÂ§o, nunca pressionar apêÂ³s "nêÂ£o"), modelo/provedor conforme orêÂ§amento.

---

## F4 ê¢â¬â Loop de mediêÂ§êÂ£o e melhoria

**Pergunta que responde:** "estêÂ¡ funcionando ê¢â¬â e como provar?"

**Os 4 sinais a instalar (verificar TODOS antes de esperar trêÂ¡fego ê¢â¬â pêÂ¡ginas novas costumam nascer sem analytics):**
1. Visitas do site principal (o analytics que o cliente jêÂ¡ tem).
2. Visitas êÂ s pêÂ¡ginas de conhecimento (atenêÂ§êÂ£o: proxy estêÂ¡tico pode escapar do analytics principal ê¢â¬â no cliente-zero usamos contadores `counterapi.dev`, pêÂºblicos e sem login).
3. Uso do agente (as prêÂ³prias tabelas do Postgres).
4. **AI Share of Voice: re-rodar a bateria v1 mensalmente** e calcular o delta contra o baseline ê¢â¬â este êÂ© o nêÂºmero do case.

**Loop semanal (liga quando houver ê¢â°Â¥20 conversas/semana; menos que isso ê¢â â quinzenal):**
1. Classificador automêÂ¡tico marca nas conversas: injection, frustraêÂ§êÂ£o, perguntas sem ficha no catêÂ¡logo, queda de qualidade.
2. RelatêÂ³rio de 10 linhas no topo: nêÂºmeros da semana + 1 decisêÂ£o pedida ao cliente.
3. Perguntas sem ficha ê¢â â viram fichas novas (F1 êÂ© contêÂ­nua).
4. Proposta de mudanêÂ§a de prompt = diff versionado + **golden set** (ê¢â°Â¥15 conversas de referêÂªncia re-executadas) + aprovaêÂ§êÂ£o do cliente. Sem aprovaêÂ§êÂ£o, nada muda. Rollback = revert do commit.
5. Share of voice estagnado apêÂ³s 3 meses ê¢â â a alavanca deixa de ser conteêÂºdo e passa a ser **autoridade externa** (as fontes que as IAs citam no lugar do cliente, mapeadas na F0: YouTube, LinkedIn, parceiros, reviews).

**OrêÂ§amento:** setup 1 semana; operaêÂ§êÂ£o ê¢â°Â¤2 h/semana de atenêÂ§êÂ£o humana.

---

## Resumo comercial

| Fase | DuraêÂ§êÂ£o | EntregêÂ¡vel pro cliente |
|---|---|---|
| F0 | 2 dias | RelatêÂ³rio de baseline (o "antes" ê¢â¬â frequentemente 0%) |
| F1 | 1ê¢â¬â2 semanas | CatêÂ¡logo de conhecimento versionado (~50 fichas revisadas) |
| F2 | 1 semana + 2ê¢â¬â6 sem. de indexaêÂ§êÂ£o | PêÂ¡ginas pêÂºblicas no domêÂ­nio dele, indexêÂ¡veis por IA |
| F3 | 2ê¢â¬â3 semanas | Agente de chat com gates de seguranêÂ§a comprovados |
| F4 | contêÂ­nuo | RelatêÂ³rio mensal de share of voice + loop de melhoria |

**PrêÂ©-requisitos do cliente:** acesso ao domêÂ­nio/site (pro proxy e robots), 1ê¢â¬â2 h/semana de revisêÂ£o durante a F1, decisor disponêÂ­vel pra aprovar transcriêÂ§êÂµes do agente, e as credenciais na hora certa (nêÂ£o antes).

**O diferencial do mêÂ©todo:** tudo êÂ© medido (antes/depois), nada êÂ© inventado (PENDENTE explêÂ­cito), nenhum gate fecha sem comando executado ê¢â¬â e o prêÂ³prio processo do cliente-zero estêÂ¡ documentado como prova (`case-ARCKHê/o-que-foi-feito-aiv.md` + `case-ARCKHê/relatorio-processo-completo-2026-07-10.md`).
