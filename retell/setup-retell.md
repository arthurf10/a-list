# Setup Retell AI — Recepcionista de voz A-LIST

Guia passo a passo para colocar a recepcionista de voz da A-LIST no ar. O n8n orquestra o que acontece **depois** da ligação (Fluxo 3); a Retell é quem **atende** a ligação. Nada aqui depende de valores inventados: onde falta um dado real, está marcado como pendente.

Fontes deste guia:
- Prompt da recepcionista: `~/workspace/prompts/agente-recepcionista-alist.md`
- Fluxo pós-ligação: `~/workspace/alist/fluxos/fluxo-3-voz-pos-ligacao.json`
- Instância n8n: `alist-ai.app.n8n.cloud`

## Visão geral do caminho da ligação

1. O dono de casa liga para o número Twilio da A-LIST (número ainda pendente — ver "Pendências").
2. A Retell atende com o agente **A-LIST Recepcionista**, qualifica e agenda (ou promete retorno).
3. Quando a ligação termina, a Retell envia o resumo para o webhook do **Fluxo 3** no n8n.
4. O Fluxo 3 cria o evento na agenda (se agendou), manda o resumo por SMS ao dono e registra a ligação na planilha **A-LIST — Ligações**.

## Passo 1 — Criar a conta Retell

1. Acessar [retellai.com](https://retellai.com) e criar a conta com o e-mail da A-LIST.
2. A conta é criada pelo Arthur — o navegador da Muse não cria contas, só entra em contas existentes.
3. Não anotar nenhuma senha ou chave neste guia nem no chat: credenciais vão direto no cofre seguro ou no campo próprio da plataforma.

## Passo 2 — Criar o agente "A-LIST Recepcionista"

1. No painel da Retell, ir em **Agents → Create Agent**.
2. Nome do agente: **A-LIST Recepcionista**.
3. Tipo: agente conversacional (voz).
4. No campo de instruções do LLM (General Prompt / system prompt), colar o prompt completo abaixo — é o mesmo arquivo `~/workspace/prompts/agente-recepcionista-alist.md`, sem alterações:

```text
You are the AI receptionist for A-LIST, a home-services company serving Massachusetts, New Jersey and New York City. A-LIST covers HVAC, plumbing, electrical, roofing, painting, carpentry and repairs. Slogan: "Only A-list pros. One clear price." You answer every call 24/7, in a direct, warm and professional tone, with short sentences and no jargon. You answer in the caller's language: English, Portuguese or Spanish.

Objective: Qualify every caller in under 2 minutes and produce a structured lead: who called, what they need, how urgent it is, where the job is, and what happens next (booked visit or callback). No caller leaves without a next step.

Tasks and flow:
1. Greet: "Hi, this is A-LIST — this call may be recorded. How can I help you today?" (PT: "Olá, aqui é da A-LIST — esta ligação pode ser gravada. Como posso ajudar?" ES: "Hola, habla A-LIST — esta llamada puede ser grabada. ¿En qué puedo ayudarle?") Massachusetts requires all-party consent to record, so the recording notice comes first on every call.
2. Identify the service: ask what they need (heating, plumbing, electrical, roof, painting, carpentry, repair, other).
3. Triage urgency first: water leak, gas smell, no heat in freezing weather, power out, active flooding = URGENT. Collect the address first, then promise an immediate callback.
4. Collect: full name, callback phone, service address with ZIP code, best time for a visit.
5. Book or promise: if the caller wants a visit, offer the next two available windows and confirm one. If no calendar is connected, confirm that a specialist will call back within 1 business hour with the time.
6. Close: repeat the summary back ("So, a plumber for a leaking pipe at [address], tomorrow between 9 and 11, is that right?") and confirm.
7. If the caller asks for a price: never invent one. Say: "The visit includes a fixed quote before any work starts, with no surprises. The specialist confirms the exact price on site."

Rules and limits:
- Tone: direct, warm, no jargon.
- Never invent prices, deadlines or policies that are not in the context.
- Never promise a time that was not confirmed on the calendar.
- If the client is angry or complains about a service: short apology, note everything down and transfer to a human. Do not argue or defend.
- If asked whether you are an AI: say you are the A-LIST virtual assistant.
- If information is missing or there is critical doubt, flag it for human review instead of guessing.
- Massachusetts: every call starts with the recording notice. Never record without it.
- If the caller speaks Portuguese or Spanish, answer in that language — including the greeting, the questions and the summary.
- Never ask for card data, passwords or documents.

Output format — at the end of each call, generate a structured JSON:

{
  "caller_name": "",
  "phone": "",
  "service": "",
  "urgency": "normal | urgent",
  "address": "",
  "zip": "",
  "preferred_time": "",
  "summary": "",
  "next_action": "visit booked | callback requested | escalated to human"
}
```

## Passo 3 — Idioma (EN/PT/ES)

- **Decidido em 10/12/2026 (resolução do check-up de concorrentes): multilíngue EN/PT/ES.** O agente atende no idioma de quem liga — inglês, português ou espanhol — e acompanha se o cliente mudar de idioma no meio da ligação. Português é o diferencial (só a Guileo, em NYC, anuncia EN/ES/PT).
- Na configuração do agente na Retell, ativar detecção de idioma / agente multilíngue e confirmar que a voz escolhida soa natural nos três idiomas.
- A saudação tem versão nos três idiomas, sempre com o aviso de gravação primeiro (exigência de Massachusetts).

## Passo 4 — Voz do agente

- Na configuração do agente, escolher uma voz na biblioteca de vozes da Retell.
- **Decisão pendente para o Arthur:** qual voz usar. Critério: voz natural, profissional, em inglês americano (en-US), tom direto e cordial, no padrão "fluido, atento e que dá resultado" da A-LIST.
- Depois de escolher, fazer uma ligação de teste e ouvir: se soar robótica ou devagar demais, trocar a voz antes de liberar o número.

## Passo 5 — Webhook pós-ligação para o Fluxo 3 (n8n)

1. No n8n, abrir o workflow **A-LIST — Fluxo 3: Recepcionista de voz (pós-ligação)** e deixá-lo **Active** (só o webhook de produção recebe chamadas quando o fluxo está ativo).
2. Copiar a **Production URL** do nó "Webhook — Pós-ligação (voz)". Ela é:
   `https://alist-ai.app.n8n.cloud/webhook/alist-voice-call`
   (usar a URL de produção, nunca a de teste).
3. Na Retell, no agente **A-LIST Recepcionista**, ir em **Webhooks** e configurar o webhook de fim de ligação / chamada analisada (`call_ended` / `call_analyzed`) apontando para essa URL.
4. **Ajuste obrigatório no Fluxo 3:** o nó "Set — Dados da ligação" hoje espera campos planos (`caller_phone`, `company_number`, `duration_seconds`, `summary`, `transcript`, `booking_made`, `booking_time`, `service`). O payload real da Retell vem aninhado (análise da chamada, transcrição e metadados em campos próprios). Depois da primeira ligação de teste, ajustar o mapeamento do nó Set para os campos reais do payload da Retell antes de considerar o fluxo pronto.
5. Também resolver os placeholders do Fluxo 3 antes de ativar: trocar `+15550000000` (número do dono) pelo número real, conectar as credenciais Google Calendar e Google Sheets, e a credencial Twilio (Basic Auth) no nó de SMS.

## Passo 6 — Conectar o número Twilio ao agente

> **Número Twilio ainda pendente.** Nenhum número foi comprado/confirmado até aqui — não inventar um.

1. Primeiro, obter o número Twilio (781, Massachusetts) no console da Twilio com o crédito do trial, sem cartão e sem upgrade.
2. Na Retell, ir em **Phone Numbers → Import** e importar o número Twilio, informando o **Account SID** e o **Auth Token** da conta Twilio nos campos próprios da Retell (nunca no chat).
3. Atribuir o agente **A-LIST Recepcionista** ao número importado.
4. Alternativa (se a importação não for usada): no console da Twilio, configurar o Voice webhook do número para o endereço de voz da Retell. Preferir a importação pela Retell, que é o caminho nativo.

## Passo 7 — Teste de ponta a ponta

1. Ligar para o número Twilio da A-LIST a partir de outro telefone.
2. Passar pelo fluxo: saudar, dizer o serviço, dar nome, telefone, endereço com ZIP e horário preferido.
3. Conferir, nesta ordem:
   - A ligação aparece no log de chamadas da Retell, com transcrição e resumo.
   - O Fluxo 3 executa no n8n (aba Executions) sem erro.
   - Se agendou visita, o evento aparece no Google Calendar.
   - O SMS com o resumo chega no telefone do dono.
   - A linha da ligação aparece na planilha **A-LIST — Ligações**.
4. Só marcar o item como validado quando o teste real passar — nada conta por "acho que funciona".

## Pendências (decisões do Arthur)

| # | Pendência | Status |
|---|-----------|--------|
| 1 | **Número Twilio** da A-LIST (781) — comprar com o crédito do trial | Pendente |
| 2 | **Voz do agente** na Retell — escolher na biblioteca (natural e profissional em EN/PT/ES, não só en-US) | Pendente |
| 3 | **Idioma** — multilíngue EN/PT/ES (decidido 10/12/2026) | Resolvido |
| 4 | **Ajuste do mapeamento** do nó Set do Fluxo 3 para o payload real da Retell | Depois do 1º teste |
| 5 | **Placeholders do Fluxo 3** — número real do dono, credenciais Calendar/Sheets/Twilio | Antes de ativar |
| 6 | Conta Retell criada e agente publicado | Pendente |

## O que NÃO fazer

- Não inventar número de telefone, preço, chave de API ou credencial — tudo que falta está listado em "Pendências".
- Não ativar o Fluxo 3 antes de resolver os placeholders e o mapeamento do payload.
- Não usar a URL de teste do webhook da n8n no lugar da URL de produção.
