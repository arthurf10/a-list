# Criar as API keys de IA — guia passo a passo

**Verificado em 10/12/2026** a partir das documentações oficiais (quickstarts e páginas de ajuda) e de guias recentes que citam essas páginas. Os nomes dos botões e menus mudam com o tempo — se um rótulo estiver diferente, procure o equivalente (API Keys / Billing / Create key).

## Regras para todas as chaves

1. **A chave aparece completa só uma vez.** Copie na hora e guarde num gerenciador de senhas. Se perder, não dá para ver de novo: é preciso criar outra e apagar a antiga.
2. **Nunca cole a chave no chat, em print, em e-mail ou em código.** Ela entra direto nas credenciais da n8n (Credentials → New) — nunca no chat.
3. **Uma chave por provedor, com nome claro**, por exemplo `A-LIST n8n`. Assim dá para revogar só aquela se vazar.
4. **Conta no app não é API key.** Ter ChatGPT Plus, Claude Pro ou assinatura do Grok não dá crédito de API: a API é outro produto, com cobrança separada.
5. **Ordem sugerida:** Gemini primeiro (é grátis), depois OpenAI (US$ 5 — é o cérebro atual dos fluxos), depois Claude (US$ 5 — vai virar o Crítico), Grok por último (valor mínimo inicial não confirmado — ver abaixo).

---

## 1. OpenAI (ChatGPT API) — cérebro atual dos fluxos 2, 4, 6 e 7

| Item | O que foi verificado |
|---|---|
| Cadastro | https://platform.openai.com — criar conta com e-mail, Google, Microsoft ou Apple |
| Onde a chave é criada | https://platform.openai.com/api-keys → **Create new secret key** |
| Cartão obrigatório? | Sim, para usar: sem crédito pré-pago as chamadas falham com `insufficient_quota` |
| Compra mínima | **US$ 5** (valor padrão sugerido: US$ 10) |
| Tier grátis? | **Não há crédito grátis para a API.** O "Free tier" da OpenAI é um limite de uso para contas novas, não tokens grátis. O quickstart oficial permite uma requisição de teste. |
| Assinatura ChatGPT cobre a API? | **Não.** ChatGPT Plus/Pro e API são cobrados separadamente. |

### Passo a passo

1. Abra https://platform.openai.com e crie a conta (ou entre com a conta que você já usa no ChatGPT — o login é o mesmo).
2. Se for a primeira vez, o console pede para criar uma **organização** e escolher um **projeto**. Toda chave pertence a um projeto — crie um projeto só para a A-LIST (ex.: `alist-prod`).
3. Pode ser pedida **verificação por telefone** para contas novas. Se aparecer, complete com o seu número.
4. No menu lateral, abra **Settings → Billing**.
5. Clique em **Add payment details** e cadastre o cartão (crédito ou débito) com o endereço de cobrança.
6. Clique em **Buy credits** (ou **Add to credit balance**) e compre **US$ 5** para começar.
7. **Atenção:** o recarregamento automático (auto-reload) pode vir ligado por padrão. Se preferir recarregar manualmente, desligue-o ou defina um limite de gasto mensal em **Settings → Organization → Limits**.
8. Agora crie a chave: vá em https://platform.openai.com/api-keys (ou menu lateral → **API Keys**).
9. Clique em **+ Create new secret key**.
10. Dê um nome (ex.: `A-LIST n8n`), escolha as permissões (**All** para uso geral) e, se houver a opção, defina uma data de expiração.
11. **Copie a chave na hora.** Ela começa com `sk-proj-` e só é exibida uma vez.

### Detalhes

- Créditos comprados **expiram após 1 ano** (no Japão, 180 dias para compras após 13/11/2026). Não compre mais do que vai usar.
- O saldo pode levar alguns minutos para aparecer depois da compra.
- A variável de ambiente padrão é `OPENAI_API_KEY` — os SDKs oficiais a leem automaticamente.

---

## 2. Anthropic Claude — vai virar o Crítico (fluxos 2 e 4)

| Item | O que foi verificado |
|---|---|
| Cadastro | https://platform.claude.com (o endereço antigo https://console.anthropic.com redireciona para cá) |
| Onde a chave é criada | No Claude Console → **Organization → Keys**, ou direto em https://platform.claude.com/keys/api-keys → **Create key** |
| Cartão obrigatório? | Sim, para usar: a API é pré-paga; sem créditos, nenhuma chamada funciona |
| Compra mínima | **US$ 5** (opções exibidas no console: US$ 5 / US$ 20 / US$ 100 ou outro valor) |
| Tier grátis? | **Não.** Segundo a documentação de preços da Anthropic, a API Claude não tem tier grátis nem teste grátis, e contas novas não incluem créditos. |
| Assinatura Claude cobre a API? | **Pro, não.** Planos Max, Ultra e Team incluem créditos mensais de API (ver "Não verificado" abaixo). |

### Passo a passo

1. Abra https://platform.claude.com e crie a conta (ou entre com o mesmo e-mail do claude.ai — as contas compartilham o login, mas a cobrança da API é separada).
2. Na primeira configuração, escolha **Individual** ou **Organization** e preencha os dados da organização e do caso de uso que o console pedir.
3. Pode ser pedida **verificação por telefone** antes de gerar chaves. Se aparecer, complete com o seu número.
4. O console pode oferecer **"Buy usage credits"** já no início — você pode clicar em **Skip for now** e comprar depois.
5. Para comprar créditos: menu lateral → **Billing** (ou https://platform.claude.com/settings/billing) → **Buy credits** → escolha o valor (mínimo US$ 5) → confirme. Os créditos ficam disponíveis na hora.
6. Para criar a chave: menu lateral → **Organization → Keys** (ou https://platform.claude.com/keys/api-keys).
7. Clique em **Create key**. Se aparecer uma tela oferecendo outras formas de conexão, escolha **Somewhere else** (ou **Continue with an API key**).
8. Preencha: **Name** (ex.: `A-LIST n8n`), **Expires** (opções: 3 horas, 1 dia, 7 dias, 30 dias, personalizado ou **Never**), **Linked account** (você mesmo, para chave pessoal, ou uma service account) e **Scope** (um workspace ou a organização inteira).
9. Clique em **Create key**.
10. **Copie a chave na hora.** Ela começa com `sk-ant-` (ex.: `sk-ant-api03-...`) e só é exibida uma vez. Se perder, crie outra — não dá para ver de novo.

### Detalhes

- Todas as compras de crédito são **não reembolsáveis** e, segundo guias recentes, os créditos expiram após 1 ano.
- A variável de ambiente padrão é `ANTHROPIC_API_KEY`.
- Comprar os primeiros US$ 5 também eleva o limite de taxa da conta (de 5 para 50 requisições por minuto, segundo guias recentes).
- No n8n, o nó da Anthropic usa a chave no cabeçalho de autorização; não confunda com o formato antigo `x-api-key` — a documentação atual lista `Authorization: Bearer` como preferido.

---

## 3. xAI Grok — alternativa/backup

| Item | O que foi verificado |
|---|---|
| Cadastro | https://console.x.ai — criar conta com Google, X, Apple, GitHub ou e-mail |
| Onde a chave é criada | No console → **API Keys** → **Create API Key** (a chave pertence a um **team**) |
| Cartão obrigatório? | Sim, para usar: o quickstart oficial diz para carregar a conta com créditos antes de usar a API |
| Compra mínima | **Não foi possível verificar** — nenhuma página oficial consultada informa um valor mínimo de compra inicial (ver "Não verificado") |
| Tier grátis? | **Não.** O quickstart, a página de billing e a de preços oficiais não listam tier grátis nem crédito de cadastro. |
| Assinatura Grok/X cobre a API? | **Não.** A conta é compartilhada com o grok.com, mas a cobrança é separada. Assinatura SuperGrok ou X não dá crédito de API. |

### Passo a passo

1. Abra https://console.x.ai e crie a conta (pode entrar com Google, X, Apple, GitHub ou e-mail; se você já usa o Grok, o mesmo login funciona).
2. **Atenção:** o console pode abrir dentro do painel do Grok (grok.com/dashboard) — a seção de API fica ao lado da assinatura e do uso. É o lugar certo.
3. Confirme no seletor qual **team** está selecionado: chaves, créditos e limites pertencem ao team, não à pessoa.
4. Abra **Billing → API spend management** e compre créditos pré-pagos com o cartão. Se houver código promocional, ele é inserido nessa mesma página.
5. Abra **API Keys** no menu lateral e clique em **Create API Key**.
6. Dê um nome que identifique onde a chave vai rodar (ex.: `A-LIST n8n`). Se o formulário oferecer restrições de modelo, endpoint ou limite, deixe liberado só o necessário.
7. Clique em criar e **copie a chave na hora.** Ela começa com `xai-` e só é exibida uma vez.
8. Guarde como variável de ambiente `XAI_API_KEY` (não use o nome `GROK_API_KEY`).

### Detalhes

- A API é compatível com o formato da OpenAI e roda em `https://api.x.ai/v1` — por isso funciona em ferramentas que aceitam um cliente OpenAI com outra URL-base.
- Quando os créditos acabam, as requisições são rejeitadas. Existe recarga automática opcional (auto top-up) com mínimo de US$ 5, segundo guias recentes.
- Faturamento mensal (invoiced billing) vem desligado por padrão e precisa ser solicitado ao time de vendas.
- A empresa aparece na documentação atual como **SpaceXSI** (novo nome da xAI) — o console, o endereço da API e o nome da variável `XAI_API_KEY` não mudaram.
- Preço indicativo do modelo principal (dez/2026, segundo a página oficial de preços citada por guias recentes): **grok-4.7 — US$ 2,00 por 1 milhão de tokens de entrada e US$ 6,00 por 1 milhão de tokens de saída** (para prompts com menos de 200 mil tokens). Confirme na página de preços antes de usar.

---

## 4. Google Gemini — grátis para começar (teste primeiro aqui)

| Item | O que foi verificado |
|---|---|
| Cadastro | https://aistudio.google.com/apikey — entrar com a conta Google (é preciso ter 18 anos ou mais) |
| Onde a chave é criada | No Google AI Studio → **Get API key** → página **API Keys** → **Create API key** |
| Cartão obrigatório? | **Não, para o tier grátis.** Cartão só é necessário para subir ao tier pago. |
| Compra mínima | Nenhuma no tier grátis. Para o tier pago, a documentação oficial pede pré-pagamento mínimo de **US$ 10** em créditos ao configurar o Cloud Billing. |
| Tier grátis? | **Sim.** Modelos selecionados (Flash / Flash-Lite) funcionam grátis dentro das cotas diárias. Os limites por projeto aparecem na página **Rate Limit** do AI Studio. |
| Assinatura Gemini (app) cobre a API? | **Não.** Os planos do app Gemini (Plus, Pro, Ultra) são outro produto — a API é cobrada à parte. |

### Passo a passo

1. Abra https://aistudio.google.com/apikey e entre com a sua conta Google.
2. Na primeira visita, aceite os **Termos de Serviço** de IA generativa. **Para usuários novos, o AI Studio cria automaticamente um projeto padrão do Google Cloud e uma chave** — ela já aparece na página de API Keys para copiar.
3. Se precisar de outra chave: clique em **Get API key** (ou, no painel esquerdo, **Dashboard → API Keys**) → **Create API key**.
4. Dê um nome à chave, escolha o projeto e clique em **Create key**.
5. **Copie a chave** com o ícone de copiar ao lado dela.
6. Se você já usa o Google Cloud, o AI Studio **não** cria projeto padrão: importe o seu projeto em **Dashboard → Projects → Import projects** (busque, selecione e clique em **Import**) e depois crie a chave na página de API Keys.
7. Guarde como variável de ambiente `GEMINI_API_KEY` (a documentação também aceita `GOOGLE_API_KEY`; se as duas existirem, `GOOGLE_API_KEY` tem prioridade).

### Detalhes

- Toda chave pertence a um projeto do Google Cloud — é o projeto que define o tier e a cobrança.
- **Desde 28/05/2026, as chaves novas do AI Studio são "auth keys"** (vinculadas a uma conta de serviço e restritas à API Gemini). A API rejeita chaves padrão antigas sem restrição — se você tiver uma chave antiga marcada como **Unrestricted**, restrinja-a para "Gemini API only" ou crie uma nova.
- Projetos importados do Google Cloud podem precisar de verificação antes de usar o tier grátis.
- Para subir ao tier pago: clique em **Set up billing** na página de API Keys ou de Projects e siga o diálogo do Cloud Billing (cartão + pré-pagamento mínimo de US$ 10).
- No tier grátis, o Google pode usar os prompts para melhorar os produtos — não envie senhas nem dados privados de clientes.

---

## Resumo — quanto custa para ter as 4

| Provedor | Para criar a chave | Para usar | Grátis? |
|---|---|---|---|
| Google Gemini | Grátis | Grátis (tier grátis, modelos Flash) | **Sim** |
| OpenAI | Grátis | **US$ 5** de crédito pré-pago (mínimo) | Não |
| Anthropic Claude | Grátis | **US$ 5** de crédito pré-pago (mínimo) | Não |
| xAI Grok | Grátis | Crédito pré-pago (valor mínimo inicial não confirmado) | Não |

**Custo mínimo confirmado para ter as 3 pagas funcionando: US$ 10** (US$ 5 OpenAI + US$ 5 Claude) + o valor dos créditos do Grok, a confirmar no console.

## Depois de criar as chaves — ligar na n8n

1. Na instância `alist-ai.app.n8n.cloud`, abra **Credentials** (menu lateral) → **+ New**.
2. Crie **uma credencial por provedor**, escolhendo o tipo correspondente (OpenAI, Anthropic, xAI/Grok, Google Gemini) e colando a chave.
3. Nunca cole a chave no chat nem em print: ela vai direto na credencial.
4. Os fluxos 2, 4, 6 e 7 usam hoje o nó da OpenAI. Para trocar o cérebro de um nó (ex.: Claude como Crítico), abra o fluxo, clique no nó de modelo e selecione a credencial do outro provedor.
5. Defina um **limite de gasto mensal** em cada console (OpenAI: Settings → Organization → Limits; Anthropic: Billing; xAI: Billing; Google: Billing) para não ter surpresa na fatura.

## O que não foi possível verificar

- **xAI — valor mínimo da primeira compra de créditos.** Nenhuma página oficial consultada (quickstart, billing, preços) informa um valor mínimo inicial. Guias de terceiros citam apenas que o auto top-up tem mínimo de US$ 5. Confirme o valor dentro do console em **Billing → API spend management** antes de comprar.
- **Anthropic — divergência sobre o mínimo.** A maioria dos guias e a tela de compra do console informam mínimo de **US$ 5,00**. Um guia cita o artigo de ajuda de cobrança da Anthropic afirmando que não há compra mínima. Na prática, considere US$ 5.
- **Anthropic — créditos mensais dos planos Max/Ultra/Team.** Guias recentes informam US$ 100/mês (Max) e US$ 200/mês (Ultra), resgatáveis vinculando a organização do Console; o Pro não inclui. Não foi confirmado numa página oficial nesta verificação.
- **OpenAI — créditos de API via assinatura ChatGPT Pro/Business.** Um guia informa que é possível vincular a assinatura e usar créditos mensais de API sem cartão na API. Não foi confirmado numa página oficial nesta verificação.
- **Preços por token.** Os valores citados (ex.: grok-4.7 US$ 2/US$ 6 por 1M de tokens) são de dezembro/2026, segundo guias que citam as páginas oficiais de preços. Preços mudam — confirme na página de preços de cada provedor antes de estimar custo.
- **Rótulos exatos dos menus.** Consoles mudam com frequência; os passos acima usam os rótulos vistos em guias e documentações de novembro–dezembro/2026. Se um botão mudou de nome, procure o equivalente.
- **"Muse" não tem API key para a n8n.** Não existe conexão da Muse como nó dentro da n8n — a Akuma orquestra por fora (importa, configura e testa os fluxos).
