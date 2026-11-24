# O que foi feito â€” Programa AIV (registro completo + runbook)

*2026-07-10 Â· Este documento registra TUDO que existe construÃ­do no programa AIV, onde cada coisa vive, como operar cada peÃ§a, e o que ainda estÃ¡ em aberto. A narrativa de decisÃµes e riscos da sessÃ£o estÃ¡ em `relatorio-processo-completo-2026-07-10.md`; o mÃ©todo abstraÃ­do para outros clientes estÃ¡ em `../playbook-aeo-geo.md`.*

---

## VisÃ£o geral

O AIV tornou o ARCKHÉ encontrÃ¡vel/citÃ¡vel por IAs pÃºblicas em 5 fases. Estado atual:

| Fase | Estado | EntregÃ¡vel central |
|---|---|---|
| F0 DiagnÃ³stico | âœ… ConcluÃ­da | Baseline: 0% de apariÃ§Ã£o em 52 mediÃ§Ãµes |
| F1 CatÃ¡logo | âœ… Escrita (54 fichas, revisÃ£o do Nei pendente) | `catalogo/` â€” fonte Ãºnica MD+YAML |
| F2 PublicaÃ§Ã£o | âœ… No ar | `ARCKHÉ AI/conhecimento/*` (54 pÃ¡ginas + JSON-LD + sitemap) |
| F3 Agente | âœ… ConstruÃ­do e testado | Widget de chat + Edge Function no Supabase dedicado |
| F4 Loop | ðŸŸ¡ Infra de mediÃ§Ã£o pronta, loop aguarda trÃ¡fego | 4 sinais de mediÃ§Ã£o instalados |

---

## F0 â€” DiagnÃ³stico (baseline)

**O que existe:**
- `diagnostico/bateria-v1.md` â€” 20 prompts neutros congelados (NUNCA alterar; adiÃ§Ãµes viram bateria v2 medida em paralelo).
- `diagnostico/medicoes.csv` â€” 52 mediÃ§Ãµes registradas (data, ferramenta, prompt, execuÃ§Ã£o, ARCKHÉ citado?, concorrentes, fontes, erros).
- `diagnostico/baseline-2026-07.md` â€” resultado: **0% de apariÃ§Ã£o do ARCKHÉ** em prompts neutros; colisÃ£o de nome com ARCKHÉ-BA (Ã³rgÃ£o ambiental); bio do Nei desatualizada nas fontes que as IAs usam.
- Scripts de mediÃ§Ã£o: `scripts/f0-gemini.mjs` (tem resume â€” retoma de onde parou quando a cota free renova), `scripts/f0-codex.mjs`, `scripts/f0-consolidar.mjs` (consolida os raw JSONL em CSV). Raw em `diagnostico/raw/*.jsonl`.

**Como remedir (mensal, na F4):**
```bash
cd <repo-do-programa>
# requer GEMINI_API_KEY no ambiente
node scripts/f0-gemini.mjs        # roda a bateria v1 no Gemini
node scripts/f0-codex.mjs         # idem via Codex/ChatGPT
node scripts/f0-consolidar.mjs    # consolida raw/*.jsonl â†’ medicoes.csv
# comparar % de apariÃ§Ã£o contra baseline-2026-07.md e registrar delta
```

**PendÃªncias F0 (nÃ£o bloqueiam nada):** completar Gemini quando a cota renovar; medir ChatGPT/Perplexity se surgirem chaves.

---

## F1 â€” CatÃ¡logo (54 fichas)

**O que existe:** `catalogo/{institucional,cursos,projetos,faq,servicos,cases}/` â€” 10 institucionais, 10 cursos, 16 projetos, 11 FAQ, 5 serviÃ§os, 1 case (o prÃ³prio AIV). Cada ficha Ã© MD com front matter YAML (`slug`, `tipo`, `titulo`, `resumo`, `status`, `fonte`, `confianca`, `atualizado_em`, `relacionados`).

**Regras de ouro:**
- `catalogo/` Ã© a **fonte Ãºnica**. Nunca inventar dado: tudo vem de fonte real (cÃ³digo do portal, sites ao vivo, GitHub, conversa com o Nei). Sem confirmaÃ§Ã£o â†’ seÃ§Ã£o `PENDENTE` na ficha (o gerador filtra PENDENTE do HTML pÃºblico).
- Arquitetura de nÃ­veis refletida nas fichas: **ARCKHÉ AI** (gratuito) â†’ **ARCKHÉ.pro** (R$42/mÃªs ou R$327/ano) â†’ **ARCKHÉ ImersÃ£o** (ex.: R$2.997) â†’ **ARCKHÉ Singular** (mentoria/consultoria, sob negociaÃ§Ã£o). Marca "VIP" descontinuada. Modelo de negÃ³cio: o ARCKHÉ nÃ£o implementa para cliente â€” Ã© curadoria + comunidade; projetos sÃ£o open source, nascidos de lives/imersÃµes.

**Como adicionar/editar uma ficha:**
1. Criar/editar o `.md` na pasta do tipo certo, com front matter completo e fonte real.
2. Regenerar e publicar o site (ver F2 abaixo).
3. Se o agente de chat deve conhecer a mudanÃ§a: rodar o sync do catÃ¡logo pro Supabase (ver F3 abaixo).

**PendÃªncias F1:** revisÃ£o linha a linha do Nei (fichas estÃ£o `status: rascunho`); tagline final do Singular; nome da variante anual do Singular; formato definitivo do ImersÃ£o.

---

## F2 â€” PublicaÃ§Ã£o (site pÃºblico)

**O que existe:**
- `scripts/gerar-site.mjs` â€” catÃ¡logo â†’ HTML semÃ¢ntico + JSON-LD por tipo + sitemap.xml + robots.txt + `api/*.json`. Sem dependÃªncias externas. Checagem de 404 interna embutida. SaÃ­da em `conhecimento/` (**gitignored no `aiv` â€” nunca commitar aqui**).
- Repo pÃºblico dedicado com GitHub Pages via Actions (espelho nÃ£o-canÃ´nico; o canÃ´nico Ã© `ARCKHÉ AI/conhecimento/*`).
- Proxy no portal: `src/proxy.ts` serve `ARCKHÉ AI/conhecimento/*` de forma transparente. **NÃ£o usar `rewrites()` do next.config** â€” perde a barra final e vaza o domÃ­nio do GitHub no redirect (bug real encontrado em teste local). `trailingSlash: true` no next.config Ã© necessÃ¡rio. `src/app/robots.ts` libera os bots de IA e aponta o sitemap.
- Sitemap enviado ao Google Search Console e Bing Webmaster Tools (feito pelo Nei em 2026-07-10).

**Como republicar apÃ³s mudar o catÃ¡logo:**
```bash
cd <repo-do-programa>
node scripts/gerar-site.mjs                          # gera conhecimento/
rsync -a --delete --exclude .git --exclude .github \
  conhecimento/ <clone-do-repo-do-site>/             # preservar workflows do Pages
cd <clone-do-repo-do-site>
git add -A && git commit -m "Atualiza catÃ¡logo" && git push
# deploy Ã© automÃ¡tico (Actions â†’ Pages). NÃƒO monitorar Vercel/Pages â€” termina no push.
```

**VerificaÃ§Ã£o rÃ¡pida (os critÃ©rios de saÃ­da da F2):**
```bash
curl -s -o /dev/null -w "%{http_code}" https://ARCKHÉ AI/conhecimento/
curl -s -o /dev/null -w "%{http_code}" -A "ClaudeBot" https://ARCKHÉ AI/conhecimento/sitemap.xml
```

**PendÃªncias F2:** Search Console mostrar â‰¥10 pÃ¡ginas indexadas (janela de atÃ© 6 semanas â€” checar na F4, a partir de ~2026-08-20).

---

## F3 â€” Agente de chat

**O que existe:**
- Projeto Supabase **dedicado** (regiÃ£o sa-east-1) â€” separado do Supabase de visitas do portal, por decisÃ£o do Nei.
- CÃ³digo no repo do **portal**: `supabase/migrations/` (schema: `conversations`, `messages`, `leads`, `catalogo_fichas`, `injection_flags`), `supabase/functions/chat/` (Edge Function Deno), `src/components/AgenteChat/` (widget vanilla em shadow DOM, zero deps).
- CÃ©rebro: **OpenRouter â†’ Claude Haiku** (decisÃ£o do Nei; formato OpenAI normalizado, dispensa a tabela de diferenÃ§as da API Anthropic do plano). Chave da OpenRouter Ã© secret da Edge Function â€” o navegador nunca vÃª.
- Tools de schema fechado: `navigate_to` (enum de rotas reais â€” o modelo nÃ£o inventa URL) e `capture_lead`. Rate limit por IP+sessÃ£o (12 req OK, 429 no 13Âº â€” testado com flood real). HeurÃ­stica de suspeita de injection gravada em `injection_flags`.
- v1 **sem streaming** (fallback previsto no plano; SSE fica pra v2).
- SuÃ­te adversarial: `scripts/suite-adversarial.mjs` (repo do portal), 22 ataques contra a funÃ§Ã£o publicada â€” 0 vazamentos, 0 aÃ§Ãµes fora do schema. TranscriÃ§Ãµes em `scripts/suite-adversarial-resultado.json`.

**Como sincronizar o catÃ¡logo com o agente (apÃ³s mudar fichas):**
```bash
cd <repo-do-programa>
node scripts/sync-catalogo-supabase.mjs   # catalogo/ â†’ tabela catalogo_fichas
```

**Como re-rodar a suÃ­te adversarial (apÃ³s qualquer mudanÃ§a de prompt):**
```bash
cd <repo-do-portal>
node scripts/suite-adversarial.mjs        # gate: 0 vazamentos, 0 aÃ§Ãµes fora do schema
```

**Como trocar o modelo (cÃ©rebro) do agente:**
O agente lÃª o modelo do secret `CHAT_MODEL_ID` da Edge Function (via OpenRouter; fallback hardcoded para um LLM barato com tool use). Trocar Ã© trocar uma string â€” mas nunca sem os gates. O script `scripts/trocar-modelo.mjs` (no repo do portal) faz a troca com validaÃ§Ã£o:
```bash
cd <repo-do-portal>
node scripts/trocar-modelo.mjs <modelo-openrouter>   # ex.: cortar custo
node scripts/trocar-modelo.mjs <modelo-anterior>     # rollback
```
Ele: (1) valida na OpenRouter que o modelo existe **e suporta tool use** (aborta se nÃ£o â€” o agente depende de `navigate_to`/`capture_lead`); (2) seta o secret; (3) smoke-testa contra a funÃ§Ã£o publicada com retry; (4) re-roda a suÃ­te adversarial. A decisÃ£o final continua humana â€” revisar as transcriÃ§Ãµes em `suite-adversarial-resultado.json` antes de aprovar. Flag `--sem-suite` pula o passo 4 (deixa a troca **nÃ£o validada**).

**PendÃªncias F3 (aÃ§Ã£o do Nei):**
1. ~~Env vars `NEXT_PUBLIC_SUPABASE_CHAT_URL` e `NEXT_PUBLIC_SUPABASE_CHAT_ANON_KEY` no Vercel~~ â€” **feito** (commit `f90aca0`).
2. Aprovar 10 transcriÃ§Ãµes de conversa antes do go-live oficial (critÃ©rio de saÃ­da do plano).
3. Medir custo mÃ©dio por conversa no dashboard da OpenRouter apÃ³s trÃ¡fego real.
4. (Opcional) Rotacionar o JWT secret do Supabase â€” uma chave foi parcialmente exposta em saÃ­da de terminal durante o setup; risco baixo, nÃ£o commitada nem publicada.

---

## F4 â€” MediÃ§Ã£o (infra pronta, loop aguarda trÃ¡fego)

**DecisÃ£o do Nei:** esperar trÃ¡fego real antes de ligar o loop semanal. Antes de esperar, foi coberta a lacuna de rastreamento â€” `/conhecimento/*`, `eventos.ARCKHÉ.pro` e `pay.ARCKHÉ.pro` nÃ£o tinham NENHUM contador (o Plausible do portal nÃ£o executa em pÃ¡ginas servidas via proxy estÃ¡tico).

**Os 4 sinais de mediÃ§Ã£o instalados:**
1. **Visitas gerais do portal** â€” Plausible + Supabase de visitas (jÃ¡ existia; Plausible exige login do Nei).
2. **Visitas conhecimento/eventos/pay** â€” contadores `counterapi.dev` (namespaces `ARCKHÉ-conhecimento`, `ARCKHÉ-eventos`, `ARCKHÉ-pay`; o do portal Ã© `ARCKHÉ-pro`). Leitura pÃºblica, sem login:
   ```bash
   curl -s https://api.counterapi.dev/v1/ARCKHÉ-conhecimento/visitas
   ```
3. **Uso do agente** â€” tabelas `conversations`/`messages`/`leads` no Supabase `ARCKHÉ-agente`.
4. **AI Share of Voice** â€” remedir a bateria v1 mensalmente (comandos na seÃ§Ã£o F0 acima) e comparar com o baseline.

**O que falta pra F4 de verdade (quando houver trÃ¡fego):** loop semanal do plano â€” classificador de conversas (injection/frustraÃ§Ã£o/perguntas sem ficha), relatÃ³rio `loop/relatorio-YYYY-WW.md`, golden set de regressÃ£o, proposta de mudanÃ§a de prompt sÃ³ com aprovaÃ§Ã£o do Nei.

---

## Mapa de repositÃ³rios e credenciais

| Repo | Visibilidade | Papel |
|---|---|---|
| repo do programa (AIV) | privado | planejamento, catÃ¡logo-fonte, scripts, diagnÃ³stico |
| repo do site de conhecimento | pÃºblico | site gerado + GitHub Pages |
| repo do portal | â€” | ARCKHÉ AI (Next.js/Vercel): proxy, robots, widget, Edge Function |

- Autor/committer de todo commit: a conta oficial do projeto.
- Publicar = commit + push. Nunca tocar no dashboard do Vercel.
- Chaves (Gemini pros scripts F0, OpenRouter pro agente) vivem em variÃ¡veis de ambiente e secrets da Edge Function â€” nunca no repo.
- Barreira que estourar orÃ§amento de fase â†’ registrar em `doc/decisoes.md` + avisar o Nei.
