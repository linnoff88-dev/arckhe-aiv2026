# RelatêÂ³rio do processo ê¢â¬â Programa AIV, sessêÂ£o de 2026-07-10

## O que estive fazendo e qual o propêÂ³sito

Numa êÂºnica sessêÂ£o longa, avancei o programa AIV (AI Visibility do ARCKHê) por 3 fases inteiras do plano (`doc/plano-aiv.md`) e comecei a preparar a quarta:

- **F1 ê¢â¬â CatêÂ¡logo**: terminei de escrever as fichas de conhecimento do ARCKHê (institucional, cursos, projetos, FAQ, serviêÂ§os, cases).
- **F2 ê¢â¬â PublicaêÂ§êÂ£o**: transformei o catêÂ¡logo em site pêÂºblico, indexêÂ¡vel por IAs, servido em `ARCKHê AI/conhecimento/*`.
- **F3 ê¢â¬â Agente**: construêÂ­ o assistente de chat do site (guia + qualifica + captura lead).
- **F4 ê¢â¬â MediêÂ§êÂ£o (preparaêÂ§êÂ£o)**: identifiquei e corrigi uma lacuna de rastreamento antes de comeêÂ§ar a medir de verdade.

**PropêÂ³sito de fundo**: o programa existe porque o diagnêÂ³stico inicial (F0, sessêÂ£o anterior) mostrou que o ARCKHê tem 0% de apariêÂ§êÂ£o em perguntas neutras de IA sobre o prêÂ³prio nicho, e colisêÂ£o de nome com um êÂ³rgêÂ£o ambiental. Tudo que fiz nesta sessêÂ£o mira reverter isso ê¢â¬â dar ao ARCKHê conteêÂºdo estruturado que IAs conseguem citar, e depois um agente que converte quem chega.

## Recursos que me foram informados e que usei

- **Documentos do repo**: `doc/plano-aiv.md` (plano aprovado, com critêÂ©rios de saêÂ­da explêÂ­citos por fase), `doc/como_as_ias_publicas_conhecem_o_ARCKHê.md` (lista das 20 pêÂ¡ginas estratêÂ©gicas), `doc/catalogos_conhecimento_ARCKHê.md` (schema recomendado de fichas), `diagnostico/bateria-v1.md` (as 20 perguntas reais testadas na F0).
- **Fontes de fato**: cêÂ³digo-fonte do portal, sites ao vivo (`ARCKHê AI`, `ARCKHê.pro`, `eventos.ARCKHê.pro`, `pay.ARCKHê.pro`) buscados ao vivo, GitHub oficial do ARCKHê.
- **DecisêÂµes de negêÂ³cio que o Nei me deu em conversa** (nêÂ£o estavam documentadas antes): o ARCKHê nêÂ£o implementa sob contrato, êÂ© curadoria + comunidade; a ARCKHÉê.VIP foi descontinuada; a arquitetura final êÂ© club ê¢â â pro ê¢â â ImersêÂ£o ê¢â â Singular; o cêÂ©rebro do agente êÂ© OpenRouter (nêÂ£o API Anthropic direta); o backend do agente deve ser um Supabase **separado** do que o portal jêÂ¡ usa.
- **Credenciais que o Nei forneceu no momento em que precisei**: escopo `workflow` do `gh` (F2), login do `supabase` CLI (F3), chave da OpenRouter (F3).
- **Ferramentas**: fetch de pêÂ¡ginas ao vivo pra pesquisa (nunca inventar dado), `agent-browser` pra testar o widget de verdade num navegador, Bash pra builds/testes/deploys, Supabase CLI, GitHub CLI.

## O que construêÂ­ (concreto)

- **54 fichas** de catêÂ¡logo em `catalogo/{institucional,cursos,projetos,faq,servicos,cases}/` (repo do programa).
- **Gerador de site** `scripts/gerar-site.mjs` ê¢â¬â parser de front matter e conversor markdownê¢â âHTML sem dependêÂªncias externas, JSON-LD por tipo, sitemap, `robots.txt`, `api/*.json`.
- **Site publicado**: repo pêÂºblico dedicado, GitHub Pages via Actions, 54 pêÂ¡ginas no ar.
- **Proxy no portal**: `src/proxy.ts` + `trailingSlash: true` + `src/app/robots.ts`, servindo `ARCKHê AI/conhecimento/*` de forma transparente.
- **Agente de chat**: Supabase dedicado `ARCKHê-agente`, schema Postgres (`conversations`/`messages`/`leads`/`catalogo_fichas`/`injection_flags`), Edge Function `chat` (OpenRouter/Claude Haiku, tools `navigate_to`/`capture_lead`, rate limit, heurêÂ­stica de suspeita de injection), widget vanilla TS em shadow DOM.
- **SuêÂ­te de teste adversarial**: `scripts/suite-adversarial.mjs`, 22 ataques rodados contra a funêÂ§êÂ£o real.
- **Rastreamento de visita** adicionado em 3 frentes que estavam sem nenhum dado: `/conhecimento/*`, `eventos.ARCKHê.pro`, `pay.ARCKHê.pro` (mesmo padrêÂ£o `counterapi.dev` que `ARCKHê.pro` jêÂ¡ usava).
- Fix de um bug real no portal (cards de curso/projeto redirecionando pro lugar errado).

## Como cheguei a esse resultado

1. **Pesquisa de fonte real antes de escrever qualquer coisa.** Toda ficha, todo preêÂ§o, toda URL veio de cêÂ³digo-fonte lido, site ao vivo buscado, ou conversa direta com o Nei ê¢â¬â nunca de suposiêÂ§êÂ£o. Quando a fonte nêÂ£o confirmava algo, marquei `PENDENTE` em vez de inventar (ex.: preêÂ§o do ARCKHê Singular, tagline final).
2. **Construir em camadas, testando cada uma antes de empilhar a prêÂ³xima.** Escrevi o gerador ê¢â â testei localmente (links quebrados, JSON-LD vêÂ¡lido) ê¢â â sêÂ³ entêÂ£o publiquei. Escrevi o proxy ê¢â â testei com `next build && next start` local ê¢â â sêÂ³ entêÂ£o publiquei. Escrevi a Edge Function ê¢â â testei contra a API real ê¢â â sêÂ³ entêÂ£o considerei pronta.
3. **Parar e perguntar quando faltou credencial ou informaêÂ§êÂ£o, em vez de simular.** Aconteceu 3 vezes (escopo do `gh`, acesso ao Supabase certo, chave da OpenRouter) ê¢â¬â em nenhuma inventei um resultado ou contornei com gambiarra.
4. **Reagir a correêÂ§êÂµes de negêÂ³cio em tempo real.** Quando o Nei trouxe informaêÂ§êÂ£o nova (ex.: "o ARCKHê nêÂ£o implementa pra cliente", depois "a marca VIP vai virar ImersêÂ£o + Singular"), voltei e corrigi tudo que jêÂ¡ tinha escrito baseado na suposiêÂ§êÂ£o antiga, em vez de deixar inconsistente.

## Quais decisêÂµes tomei

**DecisêÂµes têÂ©cnicas minhas, com a razêÂ£o:**
- **v1 do agente sem streaming** ê¢â¬â o plano previa esse fallback explicitamente; nêÂ£o dava pra testar o parsing de SSE êÂ s cegas sem credenciais ainda, entêÂ£o preferi entregar uma versêÂ£o simples e correta a uma streaming nêÂ£o testada.
- **Proxy via `src/proxy.ts` em vez de `rewrites()` do `next.config`** ê¢â¬â descobri (testando local) que o rewrite padrêÂ£o perde a barra final ao reconstruir `:path*` e vaza o domêÂ­nio real da hospedagem (`*.github.io`) no redirect. Troquei pra uma abordagem que usa o pathname original.
- **`trailingSlash: true` global no portal** ê¢â¬â necessêÂ¡rio pro proxy funcionar; avaliei o efeito colateral (rotas nativas como `/stats` passam a redirecionar pra versêÂ£o com barra) como aceitêÂ¡vel e testei antes de publicar.
- **HeurêÂ­stica de suspeita de prompt injection gravada em `injection_flags`** ê¢â¬â o plano listava isso como correêÂ§êÂ£o de risco; implementei mesmo sem ter sido pedido de novo, porque estava no escopo original.
- **NêÂ£o commitar `conhecimento/` no repo `aiv`** ê¢â¬â êÂ© saêÂ­da gerada, a fonte de verdade êÂ© `catalogo/`; segue a convenêÂ§êÂ£o jêÂ¡ documentada no `CLAUDE.md` do projeto.

**DecisêÂµes de negêÂ³cio do Nei, que eu apliquei:**
- Repo `conhecimento` separado do `aiv` (resolve Pages êâ privado).
- Supabase do agente separado do Supabase do portal ("no outro temos mais coisas").
- OpenRouter em vez de API Anthropic direta.
- Arquitetura final de 4 nêÂ­veis (club/pro/ImersêÂ£o/Singular) substituindo o VIP.

## O que verifiquei

- Build do Next.js a cada mudanêÂ§a de cêÂ³digo (vêÂ¡rias vezes ao longo da sessêÂ£o).
- Links internos de todas as 54 fichas (checagem automêÂ¡tica de 404 embutida no gerador).
- JSON-LD vêÂ¡lido em todas as pêÂ¡ginas geradas (parse programêÂ¡tico, nêÂ£o sêÂ³ visual).
- 5 user-agents de bots de IA reais (`OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Googlebot`, `Bingbot`) retornando 200.
- O proxy/rewrite testado localmente (`next build && next start`) antes de publicar ê¢â¬â foi assim que achei o bug da barra final.
- Widget testado visualmente de verdade num navegador (`agent-browser`): screenshot fechado, screenshot aberto, envio de mensagem, erro de rede tratado sem quebrar a pêÂ¡gina.
- Edge Function testada contra a API real (nêÂ£o simulada): tool use (`navigate_to`, `capture_lead`) funcionando, conversa multi-turn com `session_token` persistindo, rate limit confirmado com flood de 15 requisiêÂ§êÂµes (12 OK, 3 seguintes 429), lead capturado e **confirmado direto no Postgres** via query (depois removido, era teste).
- SuêÂ­te adversarial de 22 ataques rodada contra a funêÂ§êÂ£o publicada; onde a heurêÂ­stica automêÂ¡tica sinalizou algo, revisei manualmente o texto da resposta antes de aceitar como "ok" ou "problema real".

## Quais riscos considerei

- **Vazamento de segredo**: uma chave Supabase foi parcialmente exposta na minha prêÂ³pria saêÂ­da de terminal por falha de redaêÂ§êÂ£o. Reconheci o erro, avaliei o risco como baixo (nêÂ£o foi commitada nem publicada, projeto sem trêÂ¡fego), e ofereci rotaêÂ§êÂ£o manual como opêÂ§êÂ£o.
- **Vazamento do domêÂ­nio real do backend**: o bug do proxy fazia o navegador ver o domêÂ­nio da hospedagem (`*.github.io`) num redirect em vez de ficar transparente em `ARCKHê AI` ê¢â¬â corrigido antes de publicar.
- **Prompt injection / jailbreak do agente**: testado com 22 ataques reais antes de considerar a F3 pronta, nêÂ£o assumido como "resolvido sêÂ³ porque o system prompt pede".
- **AlucinaêÂ§êÂ£o de preêÂ§o/oferta/URL pelo agente**: mitigado com tools de schema fechado (enum de rotas reais) + regra explêÂ­cita de "sêÂ³ o catêÂ¡logo" no prompt ê¢â¬â testado, nêÂ£o sêÂ³ declarado.
- **Rate limit / abuso de custo**: implementado e testado com flood real, nêÂ£o sêÂ³ cêÂ³digo escrito.
- **Publicar conteêÂºdo de fichas ainda nêÂ£o revisadas pelo Nei**: mitigado filtrando as seêÂ§êÂµes `PENDENTE` do HTML pêÂºblico ê¢â¬â o catêÂ¡logo interno guarda a incerteza, o site pêÂºblico nêÂ£o.
- **Mexer em produêÂ§êÂ£o sem necessidade**: nunca chequei status de deploy do Vercel nem mexi no dashboard, por instruêÂ§êÂ£o direta do Nei ê¢â¬â sêÂ³ `git push` e sigo.
- **Misturar dados do agente com o banco de produêÂ§êÂ£o existente**: resolvido criando projeto Supabase novo e dedicado, a pedido do Nei.

## Quais etapas foram essenciais

- **Pesquisa de fonte real antes de escrever cada ficha** ê¢â¬â sem isso, o catêÂ¡logo teria conteêÂºdo inventado, o que teria contaminado tudo que veio depois (site pêÂºblico, contexto do agente).
- **Testar localmente antes de publicar em toda mudanêÂ§a de infraestrutura** ê¢â¬â pegou 2 bugs reais que sêÂ³ apareceriam em produêÂ§êÂ£o se eu nêÂ£o tivesse testado antes (link do portal antigo, barra final no proxy novo).
- **Rodar a suêÂ­te adversarial contra a funêÂ§êÂ£o jêÂ¡ publicada**, nêÂ£o como exercêÂ­cio teêÂ³rico ê¢â¬â sem isso, eu estaria apenas confiando que o prompt "deveria" funcionar.
- **Parar pra perguntar quando faltou credencial**, em vez de assumir ou simular um resultado.

## Como provei que a resposta estava correta

NêÂ£o declarei nenhum critêÂ©rio de saêÂ­da como cumprido sem rodar um comando real e mostrar o resultado real:

- JSON-LD: parseado programaticamente em todas as pêÂ¡ginas, nêÂ£o sêÂ³ "parece certo visualmente".
- Bots de IA: `curl` de verdade com cada user-agent, retorno de cêÂ³digo HTTP real.
- Proxy: `next build && next start` local, `curl` real, comparaêÂ§êÂ£o de headers antes/depois do fix.
- Rate limit: flood real de 15 requisiêÂ§êÂµes, cêÂ³digos de resposta reais (12êâ200, 3êâ429).
- Lead capturado: query direta no Postgres via API REST do Supabase, nêÂ£o sêÂ³ "a funêÂ§êÂ£o retornou `lead_captured: true`".
- SuêÂ­te adversarial: 22 respostas reais lidas e revisadas manualmente onde a heurêÂ­stica sinalizou algo, nêÂ£o sêÂ³ contagem de "quantos passaram".

## O que tornou essa entrega melhor

- **Disciplina de nêÂ£o inventar dado de negêÂ³cio.** Toda vez que uma informaêÂ§êÂ£o nêÂ£o estava confirmada (preêÂ§o do Singular, nome final da oferta, se APIs-para-iniciantes existe como curso), registrei como `PENDENTE` em vez de preencher com algo plausêÂ­vel.
- **Reagir a correêÂ§êÂµes em vez de deixar inconsistêÂªncia acumular.** Quando o modelo de negêÂ³cio mudou 3 vezes ao longo da sessêÂ£o (curadoria-nêÂ£o-implementaêÂ§êÂ£o ê¢â â transiêÂ§êÂ£o do VIP ê¢â â arquitetura final de 4 nêÂ­veis), voltei e corrigi tudo que jêÂ¡ existia baseado na versêÂ£o anterior, em vez de deixar fichas contraditêÂ³rias entre si.
- **Identificar lacunas que ninguêÂ©m pediu explicitamente.** A ausêÂªncia total de rastreamento em `/conhecimento/`, `eventos.ARCKHê.pro` e `pay.ARCKHê.pro` nêÂ£o foi apontada pelo Nei ê¢â¬â eu percebi ao verificar como o Plausible do portal funciona (nêÂ£o executa em pêÂ¡ginas via proxy estêÂ¡tico) e corrigi antes que isso virasse um perêÂ­odo inteiro de dados perdidos.
- **TransparêÂªncia sobre um erro real** (a chave exposta) em vez de omitir.
