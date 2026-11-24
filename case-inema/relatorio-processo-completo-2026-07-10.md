# RelatÃ³rio do processo â€” Programa AIV, sessÃ£o de 2026-07-10

## O que estive fazendo e qual o propÃ³sito

Numa Ãºnica sessÃ£o longa, avancei o programa AIV (AI Visibility do ARCKHÉ) por 3 fases inteiras do plano (`doc/plano-aiv.md`) e comecei a preparar a quarta:

- **F1 â€” CatÃ¡logo**: terminei de escrever as fichas de conhecimento do ARCKHÉ (institucional, cursos, projetos, FAQ, serviÃ§os, cases).
- **F2 â€” PublicaÃ§Ã£o**: transformei o catÃ¡logo em site pÃºblico, indexÃ¡vel por IAs, servido em `ARCKHÉ AI/conhecimento/*`.
- **F3 â€” Agente**: construÃ­ o assistente de chat do site (guia + qualifica + captura lead).
- **F4 â€” MediÃ§Ã£o (preparaÃ§Ã£o)**: identifiquei e corrigi uma lacuna de rastreamento antes de comeÃ§ar a medir de verdade.

**PropÃ³sito de fundo**: o programa existe porque o diagnÃ³stico inicial (F0, sessÃ£o anterior) mostrou que o ARCKHÉ tem 0% de apariÃ§Ã£o em perguntas neutras de IA sobre o prÃ³prio nicho, e colisÃ£o de nome com um Ã³rgÃ£o ambiental. Tudo que fiz nesta sessÃ£o mira reverter isso â€” dar ao ARCKHÉ conteÃºdo estruturado que IAs conseguem citar, e depois um agente que converte quem chega.

## Recursos que me foram informados e que usei

- **Documentos do repo**: `doc/plano-aiv.md` (plano aprovado, com critÃ©rios de saÃ­da explÃ­citos por fase), `doc/como_as_ias_publicas_conhecem_o_ARCKHÉ.md` (lista das 20 pÃ¡ginas estratÃ©gicas), `doc/catalogos_conhecimento_ARCKHÉ.md` (schema recomendado de fichas), `diagnostico/bateria-v1.md` (as 20 perguntas reais testadas na F0).
- **Fontes de fato**: cÃ³digo-fonte do portal, sites ao vivo (`ARCKHÉ AI`, `ARCKHÉ.pro`, `eventos.ARCKHÉ.pro`, `pay.ARCKHÉ.pro`) buscados ao vivo, GitHub oficial do ARCKHÉ.
- **DecisÃµes de negÃ³cio que o Nei me deu em conversa** (nÃ£o estavam documentadas antes): o ARCKHÉ nÃ£o implementa sob contrato, Ã© curadoria + comunidade; a marca ARCKHÉ.VIP foi descontinuada; a arquitetura final Ã© club â†’ pro â†’ ImersÃ£o â†’ Singular; o cÃ©rebro do agente Ã© OpenRouter (nÃ£o API Anthropic direta); o backend do agente deve ser um Supabase **separado** do que o portal jÃ¡ usa.
- **Credenciais que o Nei forneceu no momento em que precisei**: escopo `workflow` do `gh` (F2), login do `supabase` CLI (F3), chave da OpenRouter (F3).
- **Ferramentas**: fetch de pÃ¡ginas ao vivo pra pesquisa (nunca inventar dado), `agent-browser` pra testar o widget de verdade num navegador, Bash pra builds/testes/deploys, Supabase CLI, GitHub CLI.

## O que construÃ­ (concreto)

- **54 fichas** de catÃ¡logo em `catalogo/{institucional,cursos,projetos,faq,servicos,cases}/` (repo do programa).
- **Gerador de site** `scripts/gerar-site.mjs` â€” parser de front matter e conversor markdownâ†’HTML sem dependÃªncias externas, JSON-LD por tipo, sitemap, `robots.txt`, `api/*.json`.
- **Site publicado**: repo pÃºblico dedicado, GitHub Pages via Actions, 54 pÃ¡ginas no ar.
- **Proxy no portal**: `src/proxy.ts` + `trailingSlash: true` + `src/app/robots.ts`, servindo `ARCKHÉ AI/conhecimento/*` de forma transparente.
- **Agente de chat**: Supabase dedicado `ARCKHÉ-agente`, schema Postgres (`conversations`/`messages`/`leads`/`catalogo_fichas`/`injection_flags`), Edge Function `chat` (OpenRouter/Claude Haiku, tools `navigate_to`/`capture_lead`, rate limit, heurÃ­stica de suspeita de injection), widget vanilla TS em shadow DOM.
- **SuÃ­te de teste adversarial**: `scripts/suite-adversarial.mjs`, 22 ataques rodados contra a funÃ§Ã£o real.
- **Rastreamento de visita** adicionado em 3 frentes que estavam sem nenhum dado: `/conhecimento/*`, `eventos.ARCKHÉ.pro`, `pay.ARCKHÉ.pro` (mesmo padrÃ£o `counterapi.dev` que `ARCKHÉ.pro` jÃ¡ usava).
- Fix de um bug real no portal (cards de curso/projeto redirecionando pro lugar errado).

## Como cheguei a esse resultado

1. **Pesquisa de fonte real antes de escrever qualquer coisa.** Toda ficha, todo preÃ§o, toda URL veio de cÃ³digo-fonte lido, site ao vivo buscado, ou conversa direta com o Nei â€” nunca de suposiÃ§Ã£o. Quando a fonte nÃ£o confirmava algo, marquei `PENDENTE` em vez de inventar (ex.: preÃ§o do ARCKHÉ Singular, tagline final).
2. **Construir em camadas, testando cada uma antes de empilhar a prÃ³xima.** Escrevi o gerador â†’ testei localmente (links quebrados, JSON-LD vÃ¡lido) â†’ sÃ³ entÃ£o publiquei. Escrevi o proxy â†’ testei com `next build && next start` local â†’ sÃ³ entÃ£o publiquei. Escrevi a Edge Function â†’ testei contra a API real â†’ sÃ³ entÃ£o considerei pronta.
3. **Parar e perguntar quando faltou credencial ou informaÃ§Ã£o, em vez de simular.** Aconteceu 3 vezes (escopo do `gh`, acesso ao Supabase certo, chave da OpenRouter) â€” em nenhuma inventei um resultado ou contornei com gambiarra.
4. **Reagir a correÃ§Ãµes de negÃ³cio em tempo real.** Quando o Nei trouxe informaÃ§Ã£o nova (ex.: "o ARCKHÉ nÃ£o implementa pra cliente", depois "a marca VIP vai virar ImersÃ£o + Singular"), voltei e corrigi tudo que jÃ¡ tinha escrito baseado na suposiÃ§Ã£o antiga, em vez de deixar inconsistente.

## Quais decisÃµes tomei

**DecisÃµes tÃ©cnicas minhas, com a razÃ£o:**
- **v1 do agente sem streaming** â€” o plano previa esse fallback explicitamente; nÃ£o dava pra testar o parsing de SSE Ã s cegas sem credenciais ainda, entÃ£o preferi entregar uma versÃ£o simples e correta a uma streaming nÃ£o testada.
- **Proxy via `src/proxy.ts` em vez de `rewrites()` do `next.config`** â€” descobri (testando local) que o rewrite padrÃ£o perde a barra final ao reconstruir `:path*` e vaza o domÃ­nio real da hospedagem (`*.github.io`) no redirect. Troquei pra uma abordagem que usa o pathname original.
- **`trailingSlash: true` global no portal** â€” necessÃ¡rio pro proxy funcionar; avaliei o efeito colateral (rotas nativas como `/stats` passam a redirecionar pra versÃ£o com barra) como aceitÃ¡vel e testei antes de publicar.
- **HeurÃ­stica de suspeita de prompt injection gravada em `injection_flags`** â€” o plano listava isso como correÃ§Ã£o de risco; implementei mesmo sem ter sido pedido de novo, porque estava no escopo original.
- **NÃ£o commitar `conhecimento/` no repo `aiv`** â€” Ã© saÃ­da gerada, a fonte de verdade Ã© `catalogo/`; segue a convenÃ§Ã£o jÃ¡ documentada no `CLAUDE.md` do projeto.

**DecisÃµes de negÃ³cio do Nei, que eu apliquei:**
- Repo `conhecimento` separado do `aiv` (resolve Pages Ã— privado).
- Supabase do agente separado do Supabase do portal ("no outro temos mais coisas").
- OpenRouter em vez de API Anthropic direta.
- Arquitetura final de 4 nÃ­veis (club/pro/ImersÃ£o/Singular) substituindo o VIP.

## O que verifiquei

- Build do Next.js a cada mudanÃ§a de cÃ³digo (vÃ¡rias vezes ao longo da sessÃ£o).
- Links internos de todas as 54 fichas (checagem automÃ¡tica de 404 embutida no gerador).
- JSON-LD vÃ¡lido em todas as pÃ¡ginas geradas (parse programÃ¡tico, nÃ£o sÃ³ visual).
- 5 user-agents de bots de IA reais (`OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Googlebot`, `Bingbot`) retornando 200.
- O proxy/rewrite testado localmente (`next build && next start`) antes de publicar â€” foi assim que achei o bug da barra final.
- Widget testado visualmente de verdade num navegador (`agent-browser`): screenshot fechado, screenshot aberto, envio de mensagem, erro de rede tratado sem quebrar a pÃ¡gina.
- Edge Function testada contra a API real (nÃ£o simulada): tool use (`navigate_to`, `capture_lead`) funcionando, conversa multi-turn com `session_token` persistindo, rate limit confirmado com flood de 15 requisiÃ§Ãµes (12 OK, 3 seguintes 429), lead capturado e **confirmado direto no Postgres** via query (depois removido, era teste).
- SuÃ­te adversarial de 22 ataques rodada contra a funÃ§Ã£o publicada; onde a heurÃ­stica automÃ¡tica sinalizou algo, revisei manualmente o texto da resposta antes de aceitar como "ok" ou "problema real".

## Quais riscos considerei

- **Vazamento de segredo**: uma chave Supabase foi parcialmente exposta na minha prÃ³pria saÃ­da de terminal por falha de redaÃ§Ã£o. Reconheci o erro, avaliei o risco como baixo (nÃ£o foi commitada nem publicada, projeto sem trÃ¡fego), e ofereci rotaÃ§Ã£o manual como opÃ§Ã£o.
- **Vazamento do domÃ­nio real do backend**: o bug do proxy fazia o navegador ver o domÃ­nio da hospedagem (`*.github.io`) num redirect em vez de ficar transparente em `ARCKHÉ AI` â€” corrigido antes de publicar.
- **Prompt injection / jailbreak do agente**: testado com 22 ataques reais antes de considerar a F3 pronta, nÃ£o assumido como "resolvido sÃ³ porque o system prompt pede".
- **AlucinaÃ§Ã£o de preÃ§o/oferta/URL pelo agente**: mitigado com tools de schema fechado (enum de rotas reais) + regra explÃ­cita de "sÃ³ o catÃ¡logo" no prompt â€” testado, nÃ£o sÃ³ declarado.
- **Rate limit / abuso de custo**: implementado e testado com flood real, nÃ£o sÃ³ cÃ³digo escrito.
- **Publicar conteÃºdo de fichas ainda nÃ£o revisadas pelo Nei**: mitigado filtrando as seÃ§Ãµes `PENDENTE` do HTML pÃºblico â€” o catÃ¡logo interno guarda a incerteza, o site pÃºblico nÃ£o.
- **Mexer em produÃ§Ã£o sem necessidade**: nunca chequei status de deploy do Vercel nem mexi no dashboard, por instruÃ§Ã£o direta do Nei â€” sÃ³ `git push` e sigo.
- **Misturar dados do agente com o banco de produÃ§Ã£o existente**: resolvido criando projeto Supabase novo e dedicado, a pedido do Nei.

## Quais etapas foram essenciais

- **Pesquisa de fonte real antes de escrever cada ficha** â€” sem isso, o catÃ¡logo teria conteÃºdo inventado, o que teria contaminado tudo que veio depois (site pÃºblico, contexto do agente).
- **Testar localmente antes de publicar em toda mudanÃ§a de infraestrutura** â€” pegou 2 bugs reais que sÃ³ apareceriam em produÃ§Ã£o se eu nÃ£o tivesse testado antes (link do portal antigo, barra final no proxy novo).
- **Rodar a suÃ­te adversarial contra a funÃ§Ã£o jÃ¡ publicada**, nÃ£o como exercÃ­cio teÃ³rico â€” sem isso, eu estaria apenas confiando que o prompt "deveria" funcionar.
- **Parar pra perguntar quando faltou credencial**, em vez de assumir ou simular um resultado.

## Como provei que a resposta estava correta

NÃ£o declarei nenhum critÃ©rio de saÃ­da como cumprido sem rodar um comando real e mostrar o resultado real:

- JSON-LD: parseado programaticamente em todas as pÃ¡ginas, nÃ£o sÃ³ "parece certo visualmente".
- Bots de IA: `curl` de verdade com cada user-agent, retorno de cÃ³digo HTTP real.
- Proxy: `next build && next start` local, `curl` real, comparaÃ§Ã£o de headers antes/depois do fix.
- Rate limit: flood real de 15 requisiÃ§Ãµes, cÃ³digos de resposta reais (12Ã—200, 3Ã—429).
- Lead capturado: query direta no Postgres via API REST do Supabase, nÃ£o sÃ³ "a funÃ§Ã£o retornou `lead_captured: true`".
- SuÃ­te adversarial: 22 respostas reais lidas e revisadas manualmente onde a heurÃ­stica sinalizou algo, nÃ£o sÃ³ contagem de "quantos passaram".

## O que tornou essa entrega melhor

- **Disciplina de nÃ£o inventar dado de negÃ³cio.** Toda vez que uma informaÃ§Ã£o nÃ£o estava confirmada (preÃ§o do Singular, nome final da oferta, se APIs-para-iniciantes existe como curso), registrei como `PENDENTE` em vez de preencher com algo plausÃ­vel.
- **Reagir a correÃ§Ãµes em vez de deixar inconsistÃªncia acumular.** Quando o modelo de negÃ³cio mudou 3 vezes ao longo da sessÃ£o (curadoria-nÃ£o-implementaÃ§Ã£o â†’ transiÃ§Ã£o do VIP â†’ arquitetura final de 4 nÃ­veis), voltei e corrigi tudo que jÃ¡ existia baseado na versÃ£o anterior, em vez de deixar fichas contraditÃ³rias entre si.
- **Identificar lacunas que ninguÃ©m pediu explicitamente.** A ausÃªncia total de rastreamento em `/conhecimento/`, `eventos.ARCKHÉ.pro` e `pay.ARCKHÉ.pro` nÃ£o foi apontada pelo Nei â€” eu percebi ao verificar como o Plausible do portal funciona (nÃ£o executa em pÃ¡ginas via proxy estÃ¡tico) e corrigi antes que isso virasse um perÃ­odo inteiro de dados perdidos.
- **TransparÃªncia sobre um erro real** (a chave exposta) em vez de omitir.
