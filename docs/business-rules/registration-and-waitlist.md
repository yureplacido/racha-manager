# Regras de negócio — inscrições e fila de espera

## Conceitos

- Capacidade deve ser configurável por edição e, quando necessário, por papel de participação.
- Papéis iniciais: `LINE` (jogador de linha) e `GOALKEEPER` (goleiro).
- A preferência habitual do membro não determina obrigatoriamente seu papel em toda edição.
- Inscrição, reserva temporária, pagamento e confirmação são conceitos distintos.

## Fluxo de inscrição

1. Participante escolhe uma edição e o papel pretendido.
2. Backend valida elegibilidade, janela de inscrição, capacidade e existência de outra inscrição incompatível.
3. Se houver vaga, cria reserva temporária com prazo.
4. Participante informa pagamento e pode anexar comprovante.
5. No MVP, administrador valida manualmente o pagamento.
6. Após validação, inscrição é confirmada; rejeição deve informar motivo e liberar ou manter a vaga conforme regra explícita.

## Reserva temporária

- Prazo inicial discutido para o grupo piloto: 30 minutos.
- O prazo deve ser configuração do grupo/edição, não constante global hard-coded.
- Se o prazo expirar sem evidência de pagamento enviada, a reserva pode ser liberada.
- Se comprovante for enviado dentro do prazo, a inscrição permanece sob análise e não deve expirar automaticamente enquanto aguarda decisão administrativa.
- Comprovante é evidência, não confirmação de liquidação.
- A expiração deve ser executada de forma confiável e idempotente.

## Fila de espera

- Filas são separadas por papel/categoria quando capacidades forem independentes.
- A ordem padrão proposta é cronológica, com timestamp de entrada e desempate determinístico.
- Quando surgir vaga, o sistema oferece a vaga ao próximo elegível.
- Oferta deve ter prazo configurável; sugestão inicial para o piloto: 30 minutos.
- Se a oferta expirar ou for recusada, o sistema tenta o próximo elegível.
- Não exigir pagamento antes de oferecer a vaga.
- Promoção deve ser atômica para evitar que duas pessoas recebam a mesma vaga.

## Estados candidatos

Estados candidatos de inscrição:
`PENDING_PAYMENT`, `PAYMENT_UNDER_REVIEW`, `CONFIRMED`, `WAITLISTED`, `OFFERED`, `EXPIRED`, `CANCELLED`, `REJECTED`.

A máquina de estados e as transições autorizadas precisam ser especificadas em OpenSpec antes da implementação.

## Grupo piloto — exemplo de configuração

- Encontros recorrentes às segundas e sextas.
- Capacidade: 10 jogadores de linha e 2 goleiros.
- Jogador de linha com colete próprio: R$ 12,00.
- Jogador de linha sem colete próprio: R$ 13,00; diferença de R$ 1,00 destinada a ajudar na lavagem dos coletes coletivos.
- Goleiros recebem R$ 20,00 por edição, pagos com recursos do caixa.

Esses valores e capacidades são apenas a configuração inicial do grupo piloto, não defaults universais do SaaS.

## Decisões pendentes

- A confirmação da inscrição de goleiro será automática ou dependerá de aprovação administrativa?
- Ao rejeitar comprovante, a vaga é liberada imediatamente ou há prazo para correção?
- Qual política de prioridade se houver empate ou intervenção administrativa?
- A fila é estritamente FIFO ou pode haver prioridade configurável?
- Qual a política para participantes que já estão confirmados quando a edição é reagendada?
