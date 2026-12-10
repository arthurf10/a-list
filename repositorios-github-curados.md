# Repositórios GitHub curados para a A-LIST

Curadoria feita em **10 de dezembro de 2026**. São **30 repositórios** públicos, todos verificados (existem, com dono e URL conferidos) e com contagem de estrelas aproximada da data da curadoria — estrela é uma foto do momento, não garantia de qualidade. Licenças foram anotadas quando visíveis; **antes de usar qualquer repo num produto comercial, abra o arquivo LICENSE do próprio repositório e confira**.

## Como usar esta lista

A A-LIST já tem sua stack decidida: **n8n + Twilio + Retell + Gemini**. Estes repositórios não são para trocar a stack — são três coisas:

1. **Peças de reposição / plano B** — se um fornecedor falhar, ficar caro ou travar (ex.: Pipecat no lugar do Retell, Sim ou Activepieces ao lado do n8n).
2. **Código de referência** — projetos prontos para copiar ideias de recepcionista de voz, follow-up e agendamento, sem reinventar a roda.
3. **Máquina de vendas** — prospecção, CRM e agendamento para o lado B2B (vender a recepcionista para empreiteiros) e o lado B2C (visita de orçamento).

**Ordem sugerida para começar:** n8n-mcp (para construir os fluxos 1–7 sem erro) → OpenOutreach (prospecção B2B) → Twenty (CRM quando a planilha não der conta) → Pipecat (plano B de voz) → Zie619/n8n-workflows (biblioteca de fluxos prontos).

## Top 5 para a A-LIST

1. **n8n** — https://github.com/n8n-io/n8n — o motor atual da A-LIST (~211 mil estrelas).
2. **Pipecat** — https://github.com/pipecat-ai/pipecat — plano B de voz auto-hospedado, com transporte Twilio (~17,7 mil).
3. **OpenOutreach** — https://github.com/eracle/OpenOutreach — agente de prospecção B2B que acha leads, explica o fit e manda e-mail (~4 mil).
4. **n8n-mcp** — https://github.com/czlonkowski/n8n-mcp — deixa um assistente de IA construir e validar fluxos n8n sem adivinhar parâmetros (~23,3 mil).
5. **Twenty** — https://github.com/twentyhq/twenty — CRM open source para substituir a planilha quando a lista de parceiros crescer (~62 mil).

---

## 1. Frameworks de agentes de IA

Para quando a A-LIST sair do n8n e precisar de lógica de agente em código — ou para entender como os agentes "pensam" antes de desenhar um fluxo.

### LangGraph — `langchain-ai/langgraph`
- **⭐ ~46 mil** · **Licença:** MIT · 🔗 https://github.com/langchain-ai/langgraph
- Grafos de agentes com estado, ciclos e checkpoints: o agente pode pausar, pedir aprovação humana e retomar.
- **Como a A-LIST usa:** modelo mental (e futuro plano B em código) para a Recepcionista: grafo com estados "atendeu → qualificou → agendou → resumiu", com pausa para aprovação humana antes de confirmar a visita — igual à regra de ouro da A-LIST (nada sai sem aprovação).

### CrewAI — `crewAIInc/crewAI`
- **⭐ ~61,6 mil** · **Licença:** MIT · 🔗 https://github.com/crewAIInc/crewAI
- Equipes de agentes com papéis (pesquisador, redator, revisor) que trabalham em sequência ou hierarquia.
- **Como a A-LIST usa:** espelho em código dos 4 agentes da A-LIST (Conteúdo, Inbox, Leads, Recepcionista): cada um vira um "crew member" com papel, ferramentas e saída definida — útil para prototipar fora do n8n antes de levar para fluxo.

### OpenAI Agents SDK — `openai/openai-agents-python`
- **⭐ ~31 mil** · **Licença:** MIT · 🔗 https://github.com/openai/openai-agents-python
- SDK leve da OpenAI para multi-agentes, com handoffs entre agentes, guardrails e pipeline de voz em tempo real.
- **Como a A-LIST usa:** referência de arquitetura para handoff voz → texto: a recepcionista de voz passa o contexto para o agente de follow-up sem perder o histórico; o VoicePipeline serve de estudo para um dia trocar o Retell por Realtime API.

### Vercel AI SDK — `vercel/ai`
- **⭐ ~28,5 mil** · **Licença:** Apache-2.0 · 🔗 https://github.com/vercel/ai
- Kit TypeScript unificado para texto, structured output, tool calling e loops de agente, com hooks de UI em streaming.
- **Como a A-LIST usa:** base para o futuro painel do parceiro (o empreiteiro vê ligações, leads e agendamentos em tempo real) e para um chat de suporte no site da A-LIST com streaming.

### Mastra — `mastra-ai/mastra`
- **⭐ ~30 mil** · **Licença:** Apache-2.0 no core; pastas `ee/` sob licença Enterprise separada · 🔗 https://github.com/mastra-ai/mastra
- Framework TypeScript para agentes com ferramentas, memória, workflows com pausa para aprovação, RAG, avaliações e observabilidade.
- **Como a A-LIST usa:** alternativa TypeScript ao n8n para a lógica dos agentes quando um fluxo visual ficar complexo demais; o workflow com pausa para aprovação humana casa com a regra "nada sai sem aprovação".

### smolagents — `huggingface/smolagents`
- **⭐ ~30,7 mil** · **Licença:** Apache-2.0 · 🔗 https://github.com/huggingface/smolagents
- Biblioteca mínima da Hugging Face em que o agente "pensa em código": escreve e executa Python como ação, com sandbox.
- **Como a A-LIST usa:** para scripts utilitários pequenos e baratos — ex.: um agente que lê a planilha de leads, cruza com o Google Calendar e devolve "quem precisa de follow-up hoje" — sem montar um fluxo n8n inteiro.

### Mem0 — `mem0ai/mem0`
- **⭐ ~70 mil** · **Licença:** Apache-2.0 · 🔗 https://github.com/mem0ai/mem0
- Camada de memória para agentes: guarda fatos sobre cada usuário/cliente entre conversas e recupera por relevância.
- **Como a A-LIST usa:** memória da recepcionista por cliente e por parceiro — "o Sr. Silva já pediu orçamento de telhado em novembro, prefere contato em português, não ligar após as 19h" — sem depender só do histórico cru da ligação.

> Para estudar exemplos prontos por framework: `ashishpatel26/500-AI-Agents-Projects` (~41 mil estrelas, MIT, https://github.com/ashishpatel26/500-AI-Agents-Projects) — índice com 500+ casos de uso de agentes organizados por framework e indústria. Não conta como linha própria aqui porque é material de estudo, não ferramenta.
>
> Aviso: o **AutoGen, da Microsoft, entrou em modo manutenção** e foi substituído pelo Microsoft Agent Framework (`microsoft/agent-framework`, ~8,6 mil estrelas, MIT). Não comece nada novo em AutoGen.

---

## 2. Templates prontos — recepcionista de IA, agente de voz e suporte

**Categoria mais fraca da lista — leia com atenção.** Não existe um "produto recepcionista de IA open source" maduro e muito usado. O que existe são projetos pequenos e novos, úteis como referência de código e ponto de partida, não como base pronta. Retell e Vapi, que a A-LIST usa/avalia, não têm repositório público equivalente.

### AI-Voice-Agents — `ibrahimm7004/AI-Voice-Agents`
- **⭐ ~2** · **Licença:** não confirmada na consulta · 🔗 https://github.com/ibrahimm7004/AI-Voice-Agents
- Agentes de voz prontos para produção: STT → LLM/agente → TTS, recepcionistas de voz, telefonia, gravação de chamadas e function calling, com Twilio, Whisper, ElevenLabs, Vapi/Retell e FastAPI.
- **Como a A-LIST usa:** o projeto mais parecido com a Recepcionista da A-LIST que existe no GitHub — copiar a estrutura do pipeline e o exemplo de recepcionista (restaurante, por telefone) e adaptar para pintura/carpintaria/telhado. Projeto minúsculo: revisar o código inteiro antes de confiar.

### agent-call — `XiyaoWang0519/agent-call`
- **⭐ ~270** · **Licença:** MIT · 🔗 https://github.com/XiyaoWang0519/agent-call
- Servidor MCP para ligações telefônicas seguras com estado, via OpenAI Realtime + Twilio; deixa um assistente de IA fazer ligações em nome do usuário.
- **Como a A-LIST usa:** protótipo de ligação de saída (outbound) — ex.: a recepcionista liga de volta para um lead perdido ou confirma a visita de orçamento por telefone — sem depender do Retell para esse caminho.

### TurnCall — `kobikis/turncall`
- **⭐ ~2** · **Licença:** MIT · 🔗 https://github.com/kobikis/turncall
- Infraestrutura de voz auto-hospedada: dá um número de telefone ao agente e deixa as pessoas ligarem. Twilio PSTN, WebRTC, WhatsApp e SMS, sobre Pipecat, com failover de provedor no meio da chamada, transferência ao vivo, base de conhecimento e análise pós-chamada.
- **Como a A-LIST usa:** plano B de longo prazo para sair do Retell: mesma promessa (número Twilio + agente de voz), mas com o código na mão e custo de infra em vez de mensalidade por minuto. Projeto de setembro/2026, minúsculo — acompanhar, não migrar agora.

### voice-agent — `huggingface/voice-agent`
- **⭐ ~23** · **Licença:** não confirmada na consulta · 🔗 https://github.com/huggingface/voice-agent
- Agente de voz da Hugging Face (speech-to-speech) para conversar no navegador.
- **Como a A-LIST usa:** referência pequena para testar voz no site da A-LIST (um "fale com a recepcionista" embutido na página) antes de investir em telefonia.

---

## 3. Vendas e prospecção — geração de leads, outreach e CRM

O motor do lado B2B: achar empreiteiros, qualificá-los, abordá-los e guardá-los num CRM.

### OpenOutreach — `eracle/OpenOutreach`
- **⭐ ~4 mil** · **Licença:** Apache-2.0 · 🔗 https://github.com/eracle/OpenOutreach
- Agente de prospecção B2B: você descreve o produto, ele acha as pessoas certas, explica por que cada uma serve e manda e-mail da sua própria caixa. CLI auto-hospedada.
- **Como a A-LIST usa:** o substituto automatizado da prospecção manual do Fluxo 7: descrever "recepcionista de IA para empresas de pintura/carpintaria em MA" e deixar o agente gerar a lista, pontuar e redigir o primeiro contato — com revisão humana antes de enviar, como manda a regra de ouro.

### Reachy — `isiraglobal/Reachy`
- **⭐ ~2** · **Licença:** MIT · 🔗 https://github.com/isiraglobal/Reachy
- Motor autônomo de prospecção B2B e cold e-mail: raspador de leads do Google Maps, redator de IA, warmup seguro de Gmail e servidor MCP.
- **Como a A-LIST usa:** exatamente o método usado para montar as listas de 15 milhas e high-ticket (Google Maps + telefone verificado), mas automatizado — e com o redator de IA escrevendo a abordagem por empresa. Projeto de outubro/2026, minúsculo: usar como referência e testar com poucos leads. Atenção: e-mail frio para empresas é prospecção B2B; nada de SMS/ligação fria para homeowners — isso continua proibido.

### first-1000-kit — `TheMattBerman/first-1000-kit`
- **⭐ ~80** (publicado em dez/2026) · **Licença:** não confirmada na consulta · 🔗 https://github.com/TheMattBerman/first-1000-kit
- Sistema open source de GTM com agentes: acha leads mornos, enriquece, pontua e redige outreach em conformidade, com as etapas pagas/de envio atrás de travas de segurança.
- **Como a A-LIST usa:** o playbook de "primeiros 1.000 clientes" aplicado aos primeiros pilotos B2B: enriquecer a lista de 80 empresas, pontuar por fit (ofício, cidade, tamanho, sinais de lead perdido) e gerar a abordagem — sem disparar nada sem revisão.

### sales-outreach-automation-langgraph — `kaymen99/sales-outreach-automation-langgraph`
- **⭐ ~420** · **Licença:** não confirmada na consulta · 🔗 https://github.com/kaymen99/sales-outreach-automation-langgraph
- Automatiza pesquisa de leads, qualificação e outreach com agentes LangGraph e mensagens personalizadas, conectado a HubSpot, Airtable e Google Sheets.
- **Como a A-LIST usa:** modelo pronto do que o Fluxo 7 deveria virar quando crescer: pesquisa → qualificação → mensagem personalizada → registro no Sheets/CRM. Atenção: último push em janeiro/2025 — código parado; usar como referência, não como dependência viva. (Existe um fork `Colten1023/...` com 1 estrela — o original é o `kaymen99`.)

### Twenty — `twentyhq/twenty`
- **⭐ ~62 mil** · **Licença:** AGPL-3.0 (arquivos enterprise sob licença comercial) · 🔗 https://github.com/twentyhq/twenty
- CRM open source moderno, alternativa a Salesforce/HubSpot, com objetos customizáveis, pipelines visuais, sync de e-mail/calendário, workflows e API completa.
- **Como a A-LIST usa:** o CRM da A-LIST quando a planilha `leads-alist.xlsx` não der mais conta: cada empresa da lista vira registro com empresa, contato, ofício, cidade, status, próximo passo e histórico de contatos — e os fluxos n8n passam a ler/escrever nele em vez de no Sheets.

### Cal.com — `calcom/cal.diy`
- **⭐ ~50,7 mil** · **Licença:** MIT (edição comunitária) · 🔗 https://github.com/calcom/cal.diy
- Infraestrutura open source de agendamento: links de reserva, disponibilidade, lembretes e integração com calendários.
- **Como a A-LIST usa:** o agendamento da visita de orçamento sem depender do Google Calendar sozinho: o homeowner recebe um link, escolhe o horário, e a confirmação alimenta o Fluxo 3. Atenção: em abril/2026 a Cal.com fechou o código comercial e o repo público virou a edição comunitária `cal.diy` (sem recursos enterprise) — é essa edição que está linkada aqui.

---

## 4. Construção de agentes no-code / low-code

Alternativas e complementos ao n8n — para prototipar rápido ou para quando um fluxo visual ficar melhor que código.

### n8n — `n8n-io/n8n`
- **⭐ ~211 mil** · **Licença:** Sustainable Use License (fair-code — não é MIT/Apache; ler os termos antes de uso comercial embutido) · 🔗 https://github.com/n8n-io/n8n
- Plataforma de automação com canvas visual, 400+ integrações e capacidades nativas de IA; é onde vivem os 7 fluxos da A-LIST.
- **Como a A-LIST usa:** já é o motor da A-LIST (instância `alist-ai.app.n8n.cloud`). O repo serve para acompanhar releases, abrir issues e, se um dia fizer sentido, auto-hospedar em vez de pagar o Cloud.

### Dify — `langgenius/dify`
- **⭐ ~162 mil** · **Licença:** Apache 2.0 modificada · 🔗 https://github.com/langgenius/dify
- Plataforma completa de apps LLM: construtor visual de agentes e workflows, RAG, base de conhecimento e observabilidade.
- **Como a A-LIST usa:** plano B / complemento ao n8n para a parte "cérebro" do agente: prototipar a recepcionista com RAG sobre a base de conhecimento da A-LIST (serviços, preços, políticas) e depois decidir se o fluxo vive no Dify ou volta para o n8n.

### Langflow — `langflow-ai/langflow`
- **⭐ ~157 mil** · **Licença:** MIT · 🔗 https://github.com/langflow-ai/langflow
- Construtor visual de agentes e fluxos de LLM, com componentes arrastáveis e suporte a múltiplos modelos.
- **Como a A-LIST usa:** bancada de testes rápida: desenhar um fluxo de qualificação de lead em minutos, testar com Gemini e só depois reescrever como fluxo n8n de produção.

### Sim — `simstudioai/sim`
- **⭐ ~30 mil** · **Licença:** Apache-2.0 (conferir o arquivo LICENSE — há capturas divergentes citando MIT) · 🔗 https://github.com/simstudioai/sim
- Workspace colaborativo para construir, implantar e monitorar agentes e workflows num canvas visual, com 270+ integrações, MCP embutido e suporte a self-host.
- **Como a A-LIST usa:** candidato a "segundo motor" ao lado do n8n: canvas parecido, mas pensado para agentes (não só automação), com monitoramento de execuções — útil quando os 7 fluxos virarem 20 e for preciso enxergar tudo.

### Activepieces — `activepieces/activepieces`
- **⭐ ~25 mil** · **Licença:** MIT na Community Edition (recursos enterprise comerciais) · 🔗 https://github.com/activepieces/activepieces
- Plataforma de automação open source (alternativa a Zapier), com builder no-code, 200+ peças prontas, aprovação humana no fluxo e cada peça virando servidor MCP.
- **Como a A-LIST usa:** plano C de automação e fonte de ideias de peças: o recurso "Human in the Loop" (o fluxo espera aprovação humana) é exatamente a regra de ouro da A-LIST — vale copiar o padrão mesmo ficando no n8n.

> **Não usar:** **Flowise** (`FlowiseAI/Flowise`, ~55,6 mil estrelas) foi **arquivado em agosto/2026, fim de vida em 31/08/2026**. Não comece nada novo nele; se algum tutorial citar, troque por Langflow ou Dify.

---

## 5. Voz e telefonia com IA — Twilio + IA, Retell, Vapi, LiveKit

O coração da Recepcionista. Retell e Vapi são comerciais e não têm repo público — abaixo estão as alternativas open source e os frameworks para construir voz do zero.

### LiveKit Agents — `livekit/agents`
- **⭐ ~15,5 mil** · **Licença:** Apache-2.0 · 🔗 https://github.com/livekit/agents
- Framework para agentes de voz em tempo real: participantes programáveis no servidor, com STT/LLM/TTS à escolha, agendamento de tarefas, MCP e telefonia (SIP).
- **Como a A-LIST usa:** o plano B mais sólido para a voz: se o Retell ficar caro ou limitado, o agente pode ser rebuildado sobre LiveKit com o número Twilio via SIP, mantendo Gemini como LLM — sem reescrever os prompts.

### Pipecat — `pipecat-ai/pipecat`
- **⭐ ~17,7 mil** · **Licença:** BSD-2-Clause · 🔗 https://github.com/pipecat-ai/pipecat
- Framework open source de pipelines de voz/multimodal (STT → LLM → TTS), com 13 transportes — incluindo Twilio e LiveKit.
- **Como a A-LIST usa:** base técnica do TurnCall e alternativa direta ao Retell: pipeline de voz com transporte Twilio, onde a A-LIST controla interrupção, detecção de turno e ferramentas (agendar, consultar disponibilidade) no próprio código.

### TEN Framework — `TEN-framework/ten-framework`
- **⭐ ~11,3 mil** · **Licença:** Apache 2.0 com condições adicionadas — a licença proíbe implantar o TEN de forma que concorra com as ofertas da Agora · 🔗 https://github.com/TEN-framework/ten-framework
- Framework da Agora para agentes de voz conversacionais em tempo real, com extensões de STT, LLM e TTS ligadas em grafo, VAD e Docker para self-host.
- **Como a A-LIST usa:** estudo de arquitetura de baixa latência (VAD, detecção de turno) para deixar a recepcionista mais natural; ler a condição de licença antes de qualquer uso comercial — a A-LIST não compete com a Agora, mas a cláusula precisa ser entendida.

### Bolna — `bolna-ai/bolna`
- **⭐ ~846** · **Licença:** MIT · 🔗 https://github.com/bolna-ai/bolna
- Framework de orquestração para apps de voz com LLM: transcritor, LLM e sintetizador ligados para chamadas em tempo real, com telefonia.
- **Como a A-LIST usa:** a opção mais "pronta para telefonia" entre as pequenas: subir um agente de voz com Twilio em poucas linhas e comparar a qualidade/latência com o Retell antes de decidir onde a voz mora.

### GetStream/Agents — `GetStream/Agents`
- **⭐ ~8,2 mil** · **Licença:** não confirmada na consulta · 🔗 https://github.com/GetStream/Agents
- Backend em Go para criar agentes de texto, voz e vídeo rapidamente, com SDKs em várias linguagens, busca, base de conhecimento, skills, integração de telefonia, sandboxes, memória e persistência.
- **Como a A-LIST usa:** se a A-LIST um dia precisar de um backend próprio para os agentes (em vez de só n8n + SaaS de voz), este é o ponto de partida com telefonia já embutida — avaliar quando o volume de chamadas justificar.

> Também existe o **vocode** (`vocodedev/vocode`, ~3,8 mil estrelas), biblioteca para assistentes de voz que atendem ligações — mas sem release há 6 meses. Só como referência de código, não como base.

---

## 6. Coleções de automação n8n

Biblioteca de fluxos prontos para copiar, adaptar e importar — o atalho mais rápido para os fluxos 1–7 e os próximos.

### n8n-workflows — `Zie619/n8n-workflows`
- **⭐ ~57 mil** · **Licença:** MIT · 🔗 https://github.com/Zie619/n8n-workflows
- Mais de 2.000 workflows n8n em JSON, com busca e documentação, cobrindo bancos de dados, IA, e-mail, CRM e mais.
- **Como a A-LIST usa:** primeira parada antes de construir qualquer fluxo novo: buscar "missed call SMS", "follow-up", "review request" ou "Google Calendar" e adaptar o JSON ao padrão da A-LIST — em vez de montar nó por nó do zero.

### awesome-n8n-templates — `enescingoz/awesome-n8n-templates`
- **⭐ ~26,7 mil** · **Licença:** CC BY 4.0 (arquivo LICENSE; o GitHub mostra NOASSERTION) · 🔗 https://github.com/enescingoz/awesome-n8n-templates
- Coleção curada de 280+ templates n8n importáveis, organizados por app: Gmail, Telegram, WhatsApp, Google Drive/Sheets, Slack, Notion, OpenAI e mais.
- **Como a A-LIST usa:** índice legível por app: procurar os templates de WhatsApp, Google Sheets e OpenAI/LLM e usar como base para os fluxos 2, 4, 5 e 6 (SMS, follow-up, resumo). Atenção: os templates são de vários autores — revisar credenciais e testar cada fluxo antes de ativar, como manda o checklist de validação.

### n8n-mcp — `czlonkowski/n8n-mcp`
- **⭐ ~23,3 mil** · **Licença:** MIT · 🔗 https://github.com/czlonkowski/n8n-mcp
- Servidor MCP que deixa Claude, ChatGPT, Cursor e outros assistentes operarem o n8n: depurar, editar, validar, testar e construir workflows em qualquer instância, sem adivinhar parâmetros de nós.
- **Como a A-LIST usa:** a ferramenta que faltou na importação dos fluxos 2, 4, 6 e 7 (quando os corpos de IA vieram vazios): com ele, um assistente valida cada nó e cada credencial antes de importar — e constrói os próximos fluxos já certos. Prioridade máxima desta lista.

---

## Fora da lista (e por quê)

- **Flowise** — arquivado em ago/2026, fim de vida. Não usar.
- **AutoGen (Microsoft)** — modo manutenção; substituído pelo Microsoft Agent Framework.
- **Template de assinaturas da Vercel (`vercel/nextjs-subscription-payments`)** — repo existe, mas a consulta desta rodada não conseguiu verificar a contagem de estrelas; por regra, só entra na lista o que foi verificado. Vale revisitar quando for montar a cobrança B2B (Stripe + Supabase).
- **Plugins de voz do OpenClaw (ex.: Amber, Twilio + OpenAI Realtime)** — citados em diretórios de plugins, mas sem confirmação de estrelas/licença nesta rodada. Fora por enquanto.
- **Retell e Vapi** — não têm repositório público equivalente; são serviços comerciais e continuam sendo a via atual da A-LIST.

## Regras de uso desta lista

1. **Nada entra em produção sem teste.** Todo fluxo ou código copiado passa pelo checklist de validação da A-LIST antes de ativar.
2. **Licença antes do uso comercial.** AGPL (Twenty), fair-code (n8n) e licenças com condições (TEN) têm obrigações — ler o LICENSE.
3. **Estrela não é qualidade.** Os projetos de ~2 estrelas (AI-Voice-Agents, TurnCall, Reachy) estão aqui pelo encaixe exato com a A-LIST, não pela popularidade — o código deles precisa ser lido inteiro antes de confiar.
4. **Revisar em 30 dias.** Estrelas, manutenção e arquivamentos mudam rápido; revalidar esta lista antes de qualquer decisão de migração.

---

## Novidades da busca direta no GitHub (10/12/2026)

Busca feita com a conta GitHub do Arthur conectada, ordenada por estrelas, nas
áreas da A-LIST. Contagens ao vivo de 10/12/2026.

### Aprendizado de agentes

- **microsoft/ai-agents-for-beginners** — ~82,7 mil · MIT · https://github.com/microsoft/ai-agents-for-beginners
  18 lições para começar a construir agentes de IA. O melhor material de estudo
  da lista — faltava na curadoria original.

### Dados web para prospectar

- **firecrawl/firecrawl** — ~218,8 mil · https://github.com/firecrawl/firecrawl
  Infraestrutura de dados web para agentes: conecta o agente à web para
  pesquisa e extração. Como a A-LIST usa: enriquecer a lista de 80 empresas
  (site, reviews, sinais de lead perdido) antes da abordagem.

### Voz e telefonia — alternativas ao Retell (novas)

- **PatterAI/Patter** — ~1,1 mil · MIT · https://github.com/PatterAI/Patter
  SDK open source de voz, "a alternativa Vapi/Retell para quem quer ter a
  stack": número de telefone em 4 linhas, Twilio/Telnyx/Plivo. O candidato
  mais direto a plano B de voz depois de Pipecat e LiveKit.
- **neural-maze/realtime-phone-agents-course** — ~1,1 mil · https://github.com/neural-maze/realtime-phone-agents-course
  Curso de agentes de voz em tempo real com Twilio para ligações ao vivo.
  Estudo direto para a Recepcionista.
- **allgpt-co/QuickVoice** — ~493 · AGPL · https://github.com/allgpt-co/QuickVoice
  Plataforma open source auto-hospedada de agentes de telefone,
  "retell-alternative", com Twilio. Acompanhar.

### Vendas — SDR e lead gen (projetos novos, pequenos)

- **issacops/opencloser-v2** — ~22 · https://github.com/issacops/opencloser-v2
  SDR de IA open source com cold calling, lead gen e CRM local — feito com
  Tauri, React, Rust e **Gemini**, e Twilio. Encaixe exato com a A-LIST,
  mas minúsculo: ler o código antes de confiar.
- **Atum246/keelead** — ~62 · https://github.com/Atum246/keelead
  Motor open source de geração de leads com 62 fontes de dados, verificação
  de e-mail e servidor MCP. Para enriquecer a prospecção B2B.
- **trycompai/crm** — ~12,4 mil · https://github.com/trycompai/crm
  CRM open source "agentic-first", feito para agentes de IA. Alternativa ao
  Twenty quando a planilha não der mais conta.

### Referência (framework clássico)

- **Significant-Gravitas/AutoGPT** — ~188,4 mil · https://github.com/Significant-Gravitas/AutoGPT
  Agentes autônomos para pesquisa, conteúdo, vendas e operações. Referência
  histórica do campo, não base para construir hoje.

### Contagens ao vivo confirmadas nesta busca

n8n ~213,6 mil · Zie619/n8n-workflows ~57,4 mil · awesome-n8n-templates ~26,8 mil ·
n8n-mcp ~23,4 mil · LiveKit Agents ~15,5 mil · bolna ~846.
