# Notificações

## Purpose

Definir notificações internas e por email para participantes e administradores, com entrega assíncrona e resiliente.

## Requirements

### Requirement: Notificação interna

O sistema MUST criar notificações internas para eventos operacionais relevantes.

#### Scenario: Pagamento aprovado

- **WHEN** pagamento de participante é confirmado
- **THEN** participante recebe notificação interna com referência à inscrição/edição

### Requirement: Notificação por email

O MVP MUST suportar envio de email para eventos relevantes quando o usuário possuir endereço de email válido e confirmado conforme política de identidade.

#### Scenario: Comprovante enviado

- **WHEN** participante envia comprovante
- **THEN** administradores autorizados do grupo recebem notificação interna e email

### Requirement: Eventos notificados

O sistema MUST suportar notificações para inscrição, comprovante enviado, pagamento aprovado/rejeitado, expiração, promoção da fila, check-in aberto, mudança de local, reagendamento e cancelamento.

#### Scenario: Reagendamento

- **WHEN** edição é reagendada
- **THEN** participantes inscritos recebem notificação com nova data e horário

### Requirement: Entrega assíncrona e confiável

O sistema MUST persistir o evento de notificação de forma transacional com a alteração de domínio ou via outbox, e processar a entrega de forma assíncrona.

#### Scenario: Provedor de email indisponível

- **WHEN** tentativa de envio de email falha
- **THEN** notificação interna permanece disponível
- **AND** entrega de email pode ser tentada novamente sem duplicar a notificação lógica

### Requirement: Isolamento por grupo

O sistema MUST garantir que notificações e seus detalhes só sejam acessíveis ao destinatário autorizado.

#### Scenario: Usuário de outro grupo

- **WHEN** usuário tenta consultar notificação que pertence a outro destinatário
- **THEN** sistema nega acesso

### Requirement: Preferência de canal e falha de entrega

O sistema MUST registrar estado de leitura e tentativas de entrega por canal, sem expor dados sensíveis em logs.
