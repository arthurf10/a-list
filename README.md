# A-LIST — Repositório central

Tudo da A-LIST vive aqui ou é apontado daqui. Nada de informação personalizada espalhada.

## O que é
Empresa de uma pessoa só com agentes de IA para home services — carpintaria, pintura, telhado, reparos, plumbing, elétrica, HVAC e afins (MA · NJ · NYC). A A-LIST é a marca e a promessa ("Only A-list pros. One clear price." / "Só profissionais de primeira linha. Preço fechado, sem surpresa."). O agente é o motor: atende, qualifica, agenda, despacha e faz follow-up.
Dois lados do mesmo mercado:
- **B2B:** vende a recepcionista de IA para empresas de carpintaria, pintura, telhado, reparos, HVAC, plumbing e elétrica — implantação + mensalidade.
- **B2C:** o dono de casa liga pra A-LIST, o agente qualifica e agenda a visita de orçamento — taxa da visita + comissão quando fecha.

## O modelo — os 4 agentes (base: Charlie Chang)
Do vídeo "How To Build $250,000 AI Agents With Claude", do Charlie Chang (chegou via reel legendado do Paulo Ary, 23/11/2026). A conta dele: conteúdo US$ 80 mil/ano, inbox US$ 85 mil/ano, leads US$ 128 mil/ano, suporte US$ 70 mil/ano — total US$ 363 mil/ano. O título diz 250 mil. É estimativa do criador, não economia garantida.
Regra de ouro, igual no vídeo: o agente rascunha e organiza — **nunca envia nada sem aprovação humana**.

| # | Agente | Faz | Arquivo |
|---|--------|-----|---------|
| 1 | Recepcionista / Suporte 24/7 | Atende toda ligação, qualifica, agenda | `~/workspace/prompts/agente-recepcionista-alist.md` |
| 2 | Conteúdo | 1 job/vídeo vira 1 semana de conteúdo | `prompts/agente-conteudo-alist.md` |
| 3 | Caixa de Entrada | Triagem das 8h em 4 pilhas + rascunhos | `prompts/agente-caixa-de-entrada-alist.md` |
| 4 | Leads / Prospecção | Acha negócio local, audita, aborda | `prompts/agente-leads-alist.md` |

## Fluxos (n8n) — ecossistema completo
- Fluxo 1 — Retorno de chamada perdida: `~/workspace/your_files/alist-fluxos/fluxo-1-retorno-chamada-perdida.json`
- Fluxo 2 — Roteador + Crítico (SMS): `fluxos/fluxo-2-roteador-critico-sms.json` (Router + Evaluator-Optimizer)
- Fluxo 3 — Recepcionista de voz (pós-ligação): `fluxos/fluxo-3-voz-pos-ligacao.json` (webhook da plataforma de voz → agenda → resumo ao dono)
- Fluxo 4 — Follow-up automático: `fluxos/fluxo-4-follow-up.json` (diário 10h; rascunho + Crítico; máx. 2 follow-ups por lead)
- Fluxo 5 — Pedido de avaliação: `fluxos/fluxo-5-pedido-avaliacao.json` (diário 18h; job concluído → SMS com link do Google)
- Fluxo 6 — Resumo da manhã: `fluxos/fluxo-6-resumo-da-manha.json` (dias úteis 8h; digest das conversas → SMS ao dono)
- Fluxo 7 — Prospecção: `fluxos/fluxo-7-prospeccao.json` (dias úteis 7h; audita prospects da planilha → rascunho de abordagem para aprovação)
- Status (10/12/2026): 7 fluxos importados e verificados na lista da instância, todos inativos; timezone America/New_York confirmada; trial com 14 dias restantes, 0/1000 execuções; nós HTTP/Twilio com Authentication None (referências de credencial da origem recusadas na importação) até as credenciais reais entrarem.

## Decisões travadas agora (sem travar a construção)
- Plataforma de voz: Retell AI (padrão; Vapi como alternativa). O n8n orquestra, a plataforma fala.
- n8n: Cloud (trial) — instância `alist-ai.app.n8n.cloud`; self-hosted depois, custo zero.
- Número do dono nos avisos: placeholder +15550000000 — trocar pelo número real na conexão. Número Twilio nos envios: placeholder +15550000001.
- Taxa da visita e % da comissão: seguem sem definição — pergunta nº 1 antes da primeira proposta a parceiro. Nada no ecossistema depende desses valores para funcionar.

## Resoluções do check-up de concorrentes (10/12/2026)
Fonte: espaço `check-up-de-concorrentes-a-list` e relatório em `~/workspace/research_notes/a-list-concorrentes-massachusetts-20261210-0730/report.md`. As lacunas viraram decisão; os 5 riscos viraram mitigação com ação. A faixa de preço abaixo é oferta-piloto a testar — não é preço final.

**Posicionamento oficial (4 ângulos):**
- "A recepcionista de IA de Boston/Revere que fala português, espanhol e inglês — e que agenda a visita, não só tira recado."
- "Você já paga pelo lead (Angi/LSA/Google). A gente garante que ele não morra no voicemail — e ainda pede o review no Google."
- "Um pro por job, verificado (HIC/CSL), sem leilão de 5 orçamentos."
- "Setup em dias, mês a mês, com garantia de 30 dias."

**Pacote B2B único:** ligação + text-back + follow-up + pedido de review no mesmo preço. Não vender text-back avulso (só text-back custa US$ 14,99–34,99/mês em produto dedicado).

**Oferta-piloto B2B a testar:** mensalidade na faixa US$ 199–349/mês + setup US$ 297–500, mês a mês, garantia de 30 dias. Âncora local: Magnet Mint (Boston) — US$ 297 setup + US$ 249/mês (500 min), verificado live. Validar nos primeiros pilotos; o relatório não recomenda preço final e não há dado público de disposição a pagar em Revere.

**Idioma:** PT/EN/ES oficial — o agente atende no idioma de quem liga. Português é o diferencial (só a Guileo, em NYC, anuncia EN/ES/PT).

**Cunha de entrada:** trades menos atendidos na frente — pintura, carpintaria, pisos, remodelação, handyman. Micro-região Revere/North Shore (Revere, Everett, Chelsea, Lynn, Malden, Saugus) antes de "Boston" genérico; scripts de intake locais (idade da casa, tipo de aquecimento, nor'easter).

**Conformidade MA:** saudação com aviso de gravação (consentimento de todas as partes); registro 10DLC/A2P iniciado cedo (leva 4–6 semanas); B2C só indica pro com HIC ativo (CSL quando a obra é estrutural) e mostra o número da licença ao homeowner; Guaranty Fund: usar o número oficial Boston.gov (até US$ 25.000).

**Mitigação dos 5 riscos:**
1. Canibalização por Jobber/Housecall Pro → pilotar primeiro com pros fora dessas plataformas; vender o serviço gerenciado (pacote + PT + setup local) contra o add-on nativo; integração Jobber/Calendly como próximo passo.
2. Dependência de plataforma → contas Twilio/Retell no nome do cliente, sem lock-in; modelo intercambiável (Gemini agora, OpenAI depois — a troca é uma URL nos nós HTTP).
3. Visita paga (B2C) → piloto pequeno primeiro (3–5 homeowners), medir aceitação antes de escalar; nada de escalar sem prova.
4. Cobrança da comissão → mecanismo decidido: taxa fixa por visita agendada/realizada + comissão só em jobs acima de um valor, com contrato escrito; valores seguem abertos.
5. Capacidade de uma pessoa → máx. 2 implantações simultâneas; lista viva: 1 piloto ou 3 em negociação nos 90 dias.

## Atendimento, métodos e validação
- Manual de atendimento (scripts EN/PT, árvore de decisão, escalonamento): `manual-atendimento-alist.md`
- Métodos (10 SOPs, do atendimento ao fechamento do piloto): `metodos-alist.md`
- Validação até 100% (36 itens: conexões, fluxos, atendimento, métodos, go-live): `validacao-alist.md`

## Configurações turbo (n8n)
- **Timezone America/New_York** (Settings → Timezone): sem isso os horários 7h/8h/10h/18h dos fluxos disparam em UTC, 4–5h fora.
- **Ativar os fluxos**: importar não basta — cada workflow precisa do toggle Active ligado (só assim o webhook de produção funciona).
- **Salvar execuções com falha**: Workflow Settings → Save failed executions ON (debug); successful OFF para não encher.
- **Error workflow global** (Settings → Error workflows): avisa quando qualquer fluxo falha.
- **Credentials uma vez só**: Twilio (Basic Auth), OpenAI (header), Google Sheets OAuth2, Google Calendar OAuth2 — reutilizadas por todos os fluxos.
- **Variables**: número do dono, número Twilio, IDs das planilhas — em vez de placeholder em cada nó.
- **Sub-workflow do Crítico**: o par Redator→Crítico dos fluxos 2 e 4 pode virar um sub-workflow reutilizável (Execute Workflow).
- **URL de produção**: os webhooks da Twilio usam a Production URL do n8n, não a de teste.

## Integrações de IA (antes de fechar 100%)
- **OpenAI** (ChatGPT API): cérebro atual dos fluxos 2, 4, 6, 7 — falta a API key.
- **Anthropic Claude**: candidato ao Crítico (melhor julgamento) — falta conta + API key.
- **xAI Grok**: alternativa/backup — falta conta + API key.
- **Google Gemini**: via Google AI Studio com a conta Google dele — falta a API key.
- **Muse (Akuma)**: sem nó na n8n — orquestra por fora (importa, configura, testa).
- Regra: conta no app (ChatGPT/Claude) não é API key — a chave é gerada no console de desenvolvedor de cada provedor e entra direto nas credenciais da n8n, nunca no chat.
- Guia passo a passo para criar as 4 chaves (verificado 10/12/2026): `guias/criar-api-keys-ia.md` — Gemini é a única com free tier sem cartão; OpenAI e Anthropic pedem US$ 5 de crédito pré-pago com cartão.

## Arquitetura de agentes (referência)
`~/workspace/prompts/agentes-ia-prompts-e-fluxos.md` — Router/Triage, Researcher, Critic/Evaluator; fluxos Prompt Chaining, Routing, Parallelization, Evaluator-Optimizer, Orchestrator-Workers; pipeline de conteúdo (Planner → Researcher → Writer → Editor). Aplicado na A-LIST: o Router classifica todo SMS recebido; o Critic avalia todo rascunho antes do envio; o Researcher é o Agente de Leads; o pipeline de conteúdo é o Agente de Conteúdo. Voz (recepcionista falando) precisa de plataforma de voz (Retell, Vapi, Goodcall) — o n8n orquestra, a plataforma fala.

## Arquivos de apoio à conexão
- Planilha de leads e contratos (única planilha em uso): `planilhas/leads-alist.xlsx` — duas abas: **Leads** (pipeline dos futuros clientes) e **Contratos** (onde ficam guardados os contratos fechados: cliente, serviço, início, mensalidade, setup, formato, status, renovação). Só cabeçalho, sem linhas de exemplo. O workbook antigo de 5 abas (`planilhas-alist.xlsx`) foi aposentado e apagado por decisão do Arthur em 10/12/2026 — nada dele era relevante. Os nós de Sheets dos fluxos seguem sem conexão (só placeholders) até a planilha de leads ser ligada.
- Guia de setup Retell: `retell/setup-retell.md` — agente A-LIST Recepcionista, webhook pós-ligação para o Fluxo 3; ajuste de mapeamento do nó Set pendente após o primeiro teste (payload Retell é aninhado).

## Plano, métricas e posts
- Plano unificado (15 págs): `~/workspace/your_files/roteiro-empresa-uma-pessoa-so-agentes-ia/roteiro-empresa-uma-pessoa-so-agentes-ia.pdf`
- Painel de métricas: `~/workspace/your_files/painel-metricas-alist/painel-metricas-alist.xlsx`
- 7 primeiros posts: `~/workspace/your_files/7-primeiros-posts-alist/7-primeiros-posts-alist.pdf`

## Parceiros e clientes
`parceiros/` — lista viva: pro, ofício, região, status (Negociação/Piloto/Ativo/Inativo), mensalidade, último contato. (Espelho da aba Receita por Parceiro do painel.)

## Padrão do agente — fluido, atento, resultado
- **Fluido:** conversa natural, frases curtas, confirma o entendimento antes de avançar.
- **Atento:** lembra o contexto, faz follow-up, transfere para humano quando precisa, nunca deixa ninguém sem próximo passo.
- **Resultado:** medido pelas 3 métricas que mandam — conversas/semana (meta 10+), lista viva (mín. 1 piloto ou 3 em negociação nos 90 dias), receita por parceiro.

## Regras que não mudam
- Nunca inventar preços, telefone, domínio, depoimento, selo ou ano de fundação.
- Taxa da visita e % da comissão sem definição — é a pergunta nº 1 antes da primeira proposta a parceiro.
- Grupos de Facebook só com OK do admin. Nada de SMS frio.
- Anúncio pago só depois, com receita entrando.
