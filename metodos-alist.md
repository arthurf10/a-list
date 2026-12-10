# Métodos — A-LIST (SOPs)

Cada método: objetivo, gatilho, passos, responsável, ferramenta e a métrica que ele alimenta.

## 1. Atender uma ligação
- **Objetivo:** qualificar o cliente e agendar a visita de orçamento.
- **Gatilho:** ligação entra no número Twilio.
- **Passos:** 1) A plataforma de voz atende com o script de saudação — incluindo o aviso de gravação exigido em Massachusetts. 2) Qualifica: serviço, cidade/ZIP, nome, telefone, urgência. 3) Se emergência, escala na hora. 4) Se novo job, agenda a visita. 5) Fluxo 3 registra a ligação e cria o evento na agenda.
- **Responsável:** agente (voz) + fluxo 3. Humano só na escalação.
- **Ferramenta:** prompt da recepcionista + fluxo 3.
- **Métrica:** conversas/semana.

## 2. Recuperar uma chamada perdida
- **Objetivo:** nenhum lead perdido por ligação não atendida.
- **Gatilho:** chamada perdida, ocupada ou falha.
- **Passos:** 1) Fluxo 1 detecta e envia o SMS de retorno em minutos. 2) Cliente responde → fluxo 2 classifica e responde. 3) Registra na planilha de Conversas.
- **Responsável:** fluxo 1 + fluxo 2.
- **Ferramenta:** fluxos 1 e 2.
- **Métrica:** conversas/semana.

## 3. Responder um SMS
- **Objetivo:** responder todo SMS com qualidade, sem erro.
- **Gatilho:** SMS recebido no número Twilio.
- **Passos:** 1) Fluxo 2: Router classifica. 2) Redator escreve o rascunho. 3) Crítico avalia. 4) PASS envia e registra; FAIL avisa o dono e aguarda revisão humana.
- **Responsável:** fluxo 2. Humano só no FAIL.
- **Ferramenta:** fluxo 2.
- **Métrica:** conversas/semana.

## 4. Fazer follow-up
- **Objetivo:** reativar leads que não responderam.
- **Gatilho:** diário, 10h — conversa com status "sent" há mais de 1 dia.
- **Passos:** 1) Fluxo 4 lê a planilha. 2) Redator escreve o follow-up. 3) Crítico avalia. 4) PASS envia; FAIL vai para revisão. 5) Máximo 2 follow-ups por lead.
- **Responsável:** fluxo 4. Humano só no FAIL.
- **Ferramenta:** fluxo 4.
- **Métrica:** conversas/semana.

## 5. Pedir avaliação no Google
- **Objetivo:** transformar job concluído em review.
- **Gatilho:** diário, 18h — job com status "concluído" e avaliação não pedida.
- **Passos:** 1) Fluxo 5 lê a planilha de Jobs. 2) Envia SMS com o link do Google. 3) Marca o job como "avaliação pedida".
- **Responsável:** fluxo 5.
- **Ferramenta:** fluxo 5.
- **Métrica:** reviews no Google (alimenta o inbound).

## 6. Enviar o resumo da manhã
- **Objetivo:** o dono começa o dia sabendo tudo o que aconteceu.
- **Gatilho:** dias úteis, 8h.
- **Passos:** 1) Fluxo 6 lê as conversas. 2) Resume em 5 linhas: novas conversas, agendamentos, follow-ups devidos, urgências. 3) Envia por SMS ao dono.
- **Responsável:** fluxo 6.
- **Ferramenta:** fluxo 6.
- **Métrica:** nenhuma — é controle.

## 7. Prospectar um negócio local
- **Objetivo:** 5 empresas qualificadas por manhã, com abordagem personalizada.
- **Gatilho:** dias úteis, 7h.
- **Passos:** 1) Agente de Leads audita empresas (perfil no Google, reviews, telefone atendido?). 2) Fluxo 7 escreve o rascunho da abordagem. 3) Dono revisa e envia. 4) Atualiza a planilha de Prospects.
- **Responsável:** Agente de Leads + fluxo 7 + humano (envio).
- **Ferramenta:** prompt do Agente de Leads + fluxo 7.
- **Métrica:** lista viva (pilotos e negociações).

## 8. Agendar uma visita de orçamento
- **Objetivo:** visita marcada, confirmada e registrada.
- **Gatilho:** cliente qualificado pede visita.
- **Passos:** 1) Antes de indicar o profissional: conferir HIC ativo (CSL quando a obra é estrutural) e mostrar o número da licença ao homeowner. 2) Agente coleta serviço, endereço, data/hora preferida. 3) Fluxo 3 cria o evento na agenda. 4) SMS de confirmação ao cliente. 5) Lembrete no dia anterior (follow-up).
- **Responsável:** agente + fluxo 3.
- **Ferramenta:** fluxo 3 + Google Calendar.
- **Métrica:** visitas agendadas/semana.

## 9. Lidar com uma reclamação
- **Objetivo:** resolver sem perder o cliente.
- **Gatilho:** Router classifica como COMPLAINT.
- **Passos:** 1) Agente pede desculpas curtas e anota tudo (o quê, quando, quem). 2) Avisa o dono por SMS na hora. 3) Humano liga de volta no mesmo dia. 4) Registra o desfecho na planilha.
- **Responsável:** humano (Arthur). O agente só acolhe e registra.
- **Ferramenta:** fluxo 2 + manual de atendimento.
- **Métrica:** reclamações resolvidas / tempo de resposta.

## 10. Fechar um piloto com parceiro
- **Objetivo:** 1 piloto ativo ou 3 parceiros em negociação nos primeiros 90 dias.
- **Gatilho:** empresa responde à abordagem.
- **Passos:** 1) Demo de 15 min (mostrar o agente atendendo). 2) Proposta: implantação + mensalidade — oferta-piloto a testar: faixa US$ 199–349/mês + setup US$ 297–500, mês a mês, garantia de 30 dias (validar nos primeiros pilotos; valores finais a definir). 3) Piloto de 14 dias. 4) Relatório de valor ao final do piloto. 5) Conversão para mensalidade ou ajuste.
- **Responsável:** humano (Arthur).
- **Ferramenta:** lista de parceiros + painel de métricas.
- **Métrica:** lista viva + receita por parceiro.
