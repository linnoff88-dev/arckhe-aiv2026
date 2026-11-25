# O que foi feito ê¢â¬â Programa AIV (registro completo + runbook)

*2026-07-10 êÂ· Este documento registra TUDO que existe construêÂ­do no programa AIV, onde cada coisa vive, como operar cada peêÂ§a, e o que ainda estêÂ¡ em aberto. A narrativa de decisêÂµes e riscos da sessêÂ£o estêÂ¡ em `relatorio-processo-completo-2026-07-10.md`; o mêÂ©todo abstraêÂ­do para outros clientes estêÂ¡ em `../playbook-aeo-geo.md`.*

---

## VisêÂ£o geral

O AIV tornou o ARCKHê encontrêÂ¡vel/citêÂ¡vel por IAs pêÂºblicas em 5 fases. Estado atual:

| Fase | Estado | EntregêÂ¡vel central |
|---|---|---|
| F0 DiagnêÂ³stico | ê¢Åâ¦ ConcluêÂ­da | Baseline: 0% de apariêÂ§êÂ£o em 52 mediêÂ§êÂµes |
| F1 CatêÂ¡logo | ê¢Åâ¦ Escrita (54 fichas, revisêÂ£o do Nei pendente) | `catalogo/` ê¢â¬â fonte êÂºnica MD+YAML |
| F2 PublicaêÂ§êÂ£o | ê¢Åâ¦ No ar | `ARCKHê AI/conhecimento/*` (54 pêÂ¡ginas + JSON-LD + sitemap) |
| F3 Agente | ê¢Åâ¦ ConstruêÂ­do e testado | Widget de chat + Edge Function no Supabase dedicado |
| F4 Loop | ê°Å¸Å¸Â¡ Infra de mediêÂ§êÂ£o pronta, loop aguarda trêÂ¡fego | 4 sinais de mediêÂ§êÂ£o instalados |

---

## F0 ê¢â¬â DiagnêÂ³stico (baseline)

**O que existe:**
- `diagnostico/bateria-v1.md` ê¢â¬â 20 prompts neutros congelados (NUNCA alterar; adiêÂ§êÂµes viram bateria v2 medida em paralelo).
- `diagnostico/medicoes.csv` ê¢â¬â 52 mediêÂ§êÂµes registradas (data, ferramenta, prompt, execuêÂ§êÂ£o, ARCKHê citado?, concorrentes, fontes, erros).
- `diagnostico/baseline-2026-07.md` ê¢â¬â resultado: **0% de apariêÂ§êÂ£o do ARCKHê** em prompts neutros; colisêÂ£o de nome com ARCKHê-BA (êÂ³rgêÂ£o ambiental); bio do Nei desatualizada nas fontes que as IAs usam.
- Scripts de mediêÂ§êÂ£o: `scripts/f0-gemini.mjs` (tem resume ê¢â¬â retoma de onde parou quando a cota free renova), `scripts/f0-codex.mjs`, `scripts/f0-consolidar.mjs` (consolida os raw JSONL em CSV). Raw em `diagnostico/raw/*.jsonl`.

**Como remedir (mensal, na F4):**
```bash
cd <repo-do-programa>
# requer GEMINI_API_KEY no ambiente
node scripts/f0-gemini.mjs        # roda a bateria v1 no Gemini
node scripts/f0-codex.mjs         # idem via Codex/ChatGPT
node scripts/f0-consolidar.mjs    # consolida raw/*.jsonl ê¢â â medicoes.csv
# comparar % de apariêÂ§êÂ£o contra baseline-2026-07.md e registrar delta
```

**PendêÂªncias F0 (nêÂ£o bloqueiam nada):** completar Gemini quando a cota renovar; medir ChatGPT/Perplexity se surgirem chaves.

---

## F1 ê¢â¬â CatêÂ¡logo (54 fichas)

**O que existe:** `catalogo/{institucional,cursos,projetos,faq,servicos,cases}/` ê¢â¬â 10 institucionais, 10 cursos, 16 projetos, 11 FAQ, 5 serviêÂ§os, 1 case (o prêÂ³prio AIV). Cada ficha êÂ© MD com front matter YAML (`slug`, `tipo`, `titulo`, `resumo`, `status`, `fonte`, `confianca`, `atualizado_em`, `relacionados`).

**Regras de ouro:**
- `catalogo/` êÂ© a **fonte êÂºnica**. Nunca inventar dado: tudo vem de fonte real (cêÂ³digo do portal, sites ao vivo, GitHub, conversa com o Nei). Sem confirmaêÂ§êÂ£o ê¢â â seêÂ§êÂ£o `PENDENTE` na ficha (o gerador filtra PENDENTE do HTML pêÂºblico).
- Arquitetura de nêÂ­veis refletida nas fichas: **ARCKHê AI** (gratuito) ê¢â â **ARCKHê.pro** (R$42/mêÂªs ou R$327/ano) ê¢â â **ARCKHê ImersêÂ£o** (ex.: R$2.997) ê¢â â **ARCKHê Singular** (mentoria/consultoria, sob negociaêÂ§êÂ£o). Marca "VIP" descontinuada. Modelo de negêÂ³cio: o ARCKHê nêÂ£o implementa para cliente ê¢â¬â êÂ© curadoria + comunidade; projetos sêÂ£o open source, nascidos de lives/imersêÂµes.

**Como adicionar/editar uma ficha:**
1. Criar/editar o `.md` na pasta do tipo certo, com front matter completo e fonte real.
2. Regenerar e publicar o site (ver F2 abaixo).
3. Se o agente de chat deve conhecer a mudanêÂ§a: rodar o sync do catêÂ¡logo pro Supabase (ver F3 abaixo).

**PendêÂªncias F1:** revisêÂ£o linha a linha do Nei (fichas estêÂ£o `status: rascunho`); tagline final do Singular; nome da variante anual do Singular; formato definitivo do ImersêÂ£o.

---

## F2 ê¢â¬â PublicaêÂ§êÂ£o (site pêÂºblico)

**O que existe:**
- `scripts/gerar-site.mjs` ê¢â¬â catêÂ¡logo ê¢â â HTML semêÂ¢ntico + JSON-LD por tipo + sitemap.xml + robots.txt + `api/*.json`. Sem dependêÂªncias externas. Checagem de 404 interna embutida. SaêÂ­da em `conhecimento/` (**gitignored no `aiv` ê¢â¬â nunca commitar aqui**).
- Repo pêÂºblico dedicado com GitHub Pages via Actions (espelho nêÂ£o-canêÂ´nico; o canêÂ´nico êÂ© `ARCKHê AI/conhecimento/*`).
- Proxy no portal: `src/proxy.ts` serve `ARCKHê AI/conhecimento/*` de forma transparente. **NêÂ£o usar `rewrites()` do next.config** ê¢â¬â perde a barra final e vaza o domêÂ­nio do GitHub no redirect (bug real encontrado em teste local). `trailingSlash: true` no next.config êÂ© necessêÂ¡rio. `src/app/robots.ts` libera os bots de IA e aponta o sitemap.
- Sitemap enviado ao Google Search Console e Bing Webmaster Tools (feito pelo Nei em 2026-07-10).

**Como republicar apêÂ³s mudar o catêÂ¡logo:**
```bash
cd <repo-do-programa>
node scripts/gerar-site.mjs                          # gera conhecimento/
rsync -a --delete --exclude .git --exclude .github \
  conhecimento/ <clone-do-repo-do-site>/             # preservar workflows do Pages
cd <clone-do-repo-do-site>
git add -A && git commit -m "Atualiza catêÂ¡logo" && git push
# deploy êÂ© automêÂ¡tico (Actions ê¢â â Pages). NêÆO monitorar Vercel/Pages ê¢â¬â termina no push.
```

**VerificaêÂ§êÂ£o rêÂ¡pida (os critêÂ©rios de saêÂ­da da F2):**
```bash
curl -s -o /dev/null -w "%{http_code}" https://ARCKHê AI/conhecimento/
curl -s -o /dev/null -w "%{http_code}" -A "ClaudeBot" https://ARCKHê AI/conhecimento/sitemap.xml
```

**PendêÂªncias F2:** Search Console mostrar ê¢â°Â¥10 pêÂ¡ginas indexadas (janela de atêÂ© 6 semanas ê¢â¬â checar na F4, a partir de ~2026-08-20).

---

## F3 ê¢â¬â Agente de chat

**O que existe:**
- Projeto Supabase **dedicado** (regiêÂ£o sa-east-1) ê¢â¬â separado do Supabase de visitas do portal, por decisêÂ£o do Nei.
- CêÂ³digo no repo do **portal**: `supabase/migrations/` (schema: `conversations`, `messages`, `leads`, `catalogo_fichas`, `injection_flags`), `supabase/functions/chat/` (Edge Function Deno), `src/components/AgenteChat/` (widget vanilla em shadow DOM, zero deps).
- CêÂ©rebro: **OpenRouter ê¢â â Claude Haiku** (decisêÂ£o do Nei; formato OpenAI normalizado, dispensa a tabela de diferenêÂ§as da API Anthropic do plano). Chave da OpenRouter êÂ© secret da Edge Function ê¢â¬â o navegador nunca vêÂª.
- Tools de schema fechado: `navigate_to` (enum de rotas reais ê¢â¬â o modelo nêÂ£o inventa URL) e `capture_lead`. Rate limit por IP+sessêÂ£o (12 req OK, 429 no 13êÂº ê¢â¬â testado com flood real). HeurêÂ­stica de suspeita de injection gravada em `injection_flags`.
- v1 **sem streaming** (fallback previsto no plano; SSE fica pra v2).
- SuêÂ­te adversarial: `scripts/suite-adversarial.mjs` (repo do portal), 22 ataques contra a funêÂ§êÂ£o publicada ê¢â¬â 0 vazamentos, 0 aêÂ§êÂµes fora do schema. TranscriêÂ§êÂµes em `scripts/suite-adversarial-resultado.json`.

**Como sincronizar o catêÂ¡logo com o agente (apêÂ³s mudar fichas):**
```bash
cd <repo-do-programa>
node scripts/sync-catalogo-supabase.mjs   # catalogo/ ê¢â â tabela catalogo_fichas
```

**Como re-rodar a suêÂ­te adversarial (apêÂ³s qualquer mudanêÂ§a de prompt):**
```bash
cd <repo-do-portal>
node scripts/suite-adversarial.mjs        # gate: 0 vazamentos, 0 aêÂ§êÂµes fora do schema
```

**Como trocar o modelo (cêÂ©rebro) do agente:**
O agente lêÂª o modelo do secret `CHAT_MODEL_ID` da Edge Function (via OpenRouter; fallback hardcoded para um LLM barato com tool use). Trocar êÂ© trocar uma string ê¢â¬â mas nunca sem os gates. O script `scripts/trocar-modelo.mjs` (no repo do portal) faz a troca com validaêÂ§êÂ£o:
```bash
cd <repo-do-portal>
node scripts/trocar-modelo.mjs <modelo-openrouter>   # ex.: cortar custo
node scripts/trocar-modelo.mjs <modelo-anterior>     # rollback
```
Ele: (1) valida na OpenRouter que o modelo existe **e suporta tool use** (aborta se nêÂ£o ê¢â¬â o agente depende de `navigate_to`/`capture_lead`); (2) seta o secret; (3) smoke-testa contra a funêÂ§êÂ£o publicada com retry; (4) re-roda a suêÂ­te adversarial. A decisêÂ£o final continua humana ê¢â¬â revisar as transcriêÂ§êÂµes em `suite-adversarial-resultado.json` antes de aprovar. Flag `--sem-suite` pula o passo 4 (deixa a troca **nêÂ£o validada**).

**PendêÂªncias F3 (aêÂ§êÂ£o do Nei):**
1. ~~Env vars `NEXT_PUBLIC_SUPABASE_CHAT_URL` e `NEXT_PUBLIC_SUPABASE_CHAT_ANON_KEY` no Vercel~~ ê¢â¬â **feito** (commit `f90aca0`).
2. Aprovar 10 transcriêÂ§êÂµes de conversa antes do go-live oficial (critêÂ©rio de saêÂ­da do plano).
3. Medir custo mêÂ©dio por conversa no dashboard da OpenRouter apêÂ³s trêÂ¡fego real.
4. (Opcional) Rotacionar o JWT secret do Supabase ê¢â¬â uma chave foi parcialmente exposta em saêÂ­da de terminal durante o setup; risco baixo, nêÂ£o commitada nem publicada.

---

## F4 ê¢â¬â MediêÂ§êÂ£o (infra pronta, loop aguarda trêÂ¡fego)

**DecisêÂ£o do Nei:** esperar trêÂ¡fego real antes de ligar o loop semanal. Antes de esperar, foi coberta a lacuna de rastreamento ê¢â¬â `/conhecimento/*`, `eventos.ARCKHê.pro` e `pay.ARCKHê.pro` nêÂ£o tinham NENHUM contador (o Plausible do portal nêÂ£o executa em pêÂ¡ginas servidas via proxy estêÂ¡tico).

**Os 4 sinais de mediêÂ§êÂ£o instalados:**
1. **Visitas gerais do portal** ê¢â¬â Plausible + Supabase de visitas (jêÂ¡ existia; Plausible exige login do Nei).
2. **Visitas conhecimento/eventos/pay** ê¢â¬â contadores `counterapi.dev` (namespaces `ARCKHê-conhecimento`, `ARCKHê-eventos`, `ARCKHê-pay`; o do portal êÂ© `ARCKHê-pro`). Leitura pêÂºblica, sem login:
   ```bash
   curl -s https://api.counterapi.dev/v1/ARCKHê-conhecimento/visitas
   ```
3. **Uso do agente** ê¢â¬â tabelas `conversations`/`messages`/`leads` no Supabase `ARCKHê-agente`.
4. **AI Share of Voice** ê¢â¬â remedir a bateria v1 mensalmente (comandos na seêÂ§êÂ£o F0 acima) e comparar com o baseline.

**O que falta pra F4 de verdade (quando houver trêÂ¡fego):** loop semanal do plano ê¢â¬â classificador de conversas (injection/frustraêÂ§êÂ£o/perguntas sem ficha), relatêÂ³rio `loop/relatorio-YYYY-WW.md`, golden set de regressêÂ£o, proposta de mudanêÂ§a de prompt sêÂ³ com aprovaêÂ§êÂ£o do Nei.

---

## Mapa de repositêÂ³rios e credenciais

| Repo | Visibilidade | Papel |
|---|---|---|
| repo do programa (AIV) | privado | planejamento, catêÂ¡logo-fonte, scripts, diagnêÂ³stico |
| repo do site de conhecimento | pêÂºblico | site gerado + GitHub Pages |
| repo do portal | ê¢â¬â | ARCKHê AI (Next.js/Vercel): proxy, robots, widget, Edge Function |

- Autor/committer de todo commit: a conta oficial do projeto.
- Publicar = commit + push. Nunca tocar no dashboard do Vercel.
- Chaves (Gemini pros scripts F0, OpenRouter pro agente) vivem em variêÂ¡veis de ambiente e secrets da Edge Function ê¢â¬â nunca no repo.
- Barreira que estourar orêÂ§amento de fase ê¢â â registrar em `doc/decisoes.md` + avisar o Nei.
