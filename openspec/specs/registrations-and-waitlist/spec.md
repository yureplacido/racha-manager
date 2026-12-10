# Inscrições e fila de espera

## Purpose

Definir inscrição por edição, reservas, análise de comprovantes, check-in elegível e fila de espera com integridade sob concorrência.

## Requirements

### Requirement: Papel de participação por edição

O sistema MUST registrar LINE ou GOALKEEPER na inscrição, sem inferir papel global obrigatório.

#### Scenario: Papel variável

- **WHEN** pessoa participa em categorias diferentes em edições distintas
- **THEN** cada inscrição mantém seu próprio papel

### Requirement: Capacidade independente por categoria

O sistema MUST controlar capacidade LINE e GOALKEEPER separadamente.

#### Scenario: Grupo piloto

- **WHEN** edição do grupo piloto é criada com configuração padrão
- **THEN** capacidade inicial é 10 LINE e 4 GOALKEEPER
- **AND** administrador autorizado pode alterar capacidades conforme configuração do grupo

### Requirement: Reserva temporária LINE

O sistema MUST criar reserva LINE com prazo inicial configurável de 30 minutos.

#### Scenario: Nenhum comprovante enviado

- **WHEN** prazo de reserva termina sem comprovante enviado
- **THEN** inscrição expira de forma idempotente
- **AND** vaga é liberada para promoção da fila

### Requirement: Comprovante enviado no prazo mantém reserva

O sistema MUST manter reserva durante análise administrativa quando comprovante é enviado dentro do prazo.

#### Scenario: Envio válido dentro dos 30 minutos

- **WHEN** participante envia comprovante antes do expires_at
- **THEN** backend registra submitted_at com timestamp confiável do servidor
- **AND** inscrição passa para PAYMENT_UNDER_REVIEW
- **AND** vaga permanece reservada até decisão administrativa ou fim das tentativas de correção
- **AND** pagamento não é marcado como PAID pelo simples upload

### Requirement: Prioridade pelo primeiro envio

O sistema MUST preservar a prioridade temporal do primeiro comprovante enviado dentro do prazo original.

#### Scenario: Aprovação fora de ordem

- **WHEN** comprovantes de participantes diferentes são aprovados em ordem diferente da ordem de envio
- **THEN** a prioridade registrada permanece baseada no primeiro submitted_at válido
- **AND** a ordem de aprovação não altera o timestamp de prioridade

### Requirement: Correção limitada de comprovante

O sistema MUST permitir no máximo três envios de comprovante por inscrição, incluindo o primeiro.

#### Scenario: Comprovante rejeitado

- **WHEN** administrador rejeita comprovante antes do limite de tentativas
- **THEN** informa motivo
- **AND** participante recebe nova janela de 30 minutos para enviar outro comprovante
- **AND** o histórico de arquivos e decisões é preservado

#### Scenario: Limite ou prazo excedido

- **WHEN** terceiro comprovante é rejeitado ou prazo de correção expira
- **THEN** inscrição é encerrada
- **AND** vaga é liberada e fila processada

### Requirement: Goleiro confirmado automaticamente

O sistema MUST confirmar inscrição GOALKEEPER automaticamente quando houver capacidade.

#### Scenario: Goleiro solicita vaga disponível

- **WHEN** goleiro elegível solicita inscrição e há vaga
- **THEN** inscrição é CONFIRMED sem pagamento
- **AND** capacidade de GOALKEEPER é consumida

### Requirement: Filas FIFO independentes

O sistema MUST manter filas independentes para LINE e GOALKEEPER, ordenadas por sequência/timestamp gerado pelo servidor.

#### Scenario: Vaga LINE liberada

- **WHEN** vaga LINE fica disponível
- **THEN** primeiro participante LINE elegível é promovido automaticamente
- **AND** recebe reserva de 30 minutos para pagar e enviar comprovante
- **AND** recebe notificação interna e email

#### Scenario: Vaga GOALKEEPER liberada

- **WHEN** vaga GOALKEEPER fica disponível
- **THEN** primeiro goleiro elegível é promovido e confirmado automaticamente
- **AND** recebe notificação

#### Scenario: Promoção concorrente

- **WHEN** múltiplas liberações ou workers tentam promover a mesma vaga
- **THEN** no máximo um participante recebe a vaga
- **AND** operação é atômica e idempotente

### Requirement: Check-in elegível

O sistema MUST exigir check-in para ambas as categorias, respeitando pré-condições diferentes.

#### Scenario: LINE sem pagamento confirmado

- **WHEN** LINE tenta fazer check-in sem Payment PAID
- **THEN** operação é rejeitada

#### Scenario: GOALKEEPER confirmado

- **WHEN** GOALKEEPER com inscrição CONFIRMED realiza check-in dentro da janela
- **THEN** check-in é registrado sem exigir pagamento

### Requirement: Cancelamento individual configurável

O sistema MUST aplicar política de cancelamento individual configurável por grupo.

#### Scenario: Política padrão do piloto

- **WHEN** participante cancela até 12 horas antes
- **THEN** vaga é liberada imediatamente
- **AND** crédito integral é concedido se outro participante ocupar a vaga
- **AND** nenhum crédito automático é concedido se a vaga permanecer sem ocupação
