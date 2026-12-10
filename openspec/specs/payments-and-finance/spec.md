# Pagamentos e financeiro

## Purpose

Definir o registro de valores devidos, pagamentos, validação administrativa e movimentações financeiras auditáveis.

## Requirements

### Requirement: Precisão monetária

O sistema MUST representar valores monetários sem ponto flutuante binário, utilizando centavos inteiros ou tipo decimal exato.

#### Scenario: Cálculo de valor devido

- **WHEN** o sistema calcula ou persiste um valor devido
- **THEN** o valor permanece exato em todas as operações e serializações

### Requirement: Separação entre comprovante e confirmação

O sistema MUST distinguir comprovante enviado de pagamento validado.

#### Scenario: Comprovante recebido

- **WHEN** um participante envia comprovante
- **THEN** o pagamento não é automaticamente marcado como confirmado
- **AND** o sistema registra o estado de análise

### Requirement: Validação manual no MVP

O MVP MUST permitir que um administrador autorizado aprove ou rejeite pagamentos informados manualmente.

#### Scenario: Aprovação administrativa

- **WHEN** um administrador autorizado aprova um pagamento
- **THEN** o sistema registra o ator, timestamp, valor e referência da decisão
- **AND** a confirmação financeira e o lançamento no caixa não são duplicados em reprocessamentos

### Requirement: Lançamentos financeiros auditáveis

O sistema MUST manter histórico de entradas, saídas, pagamentos a participantes, despesas, créditos, reembolsos e ajustes conforme catálogo aprovado.

#### Scenario: Correção de lançamento

- **WHEN** um lançamento confirmado precisa ser corrigido
- **THEN** o sistema cria lançamento compensatório ou de ajuste
- **AND** preserva o lançamento original

### Requirement: Idempotência de eventos externos

Integrações futuras de pagamento MUST processar eventos externos de forma idempotente.

#### Scenario: Evento de pagamento duplicado

- **WHEN** o provedor envia novamente o mesmo evento
- **THEN** o sistema não duplica confirmação nem lançamento financeiro

### Requirement: Política de cancelamento com valor pago

A política de crédito ou reembolso após cancelamento MUST ser definida pelo responsável pelo produto antes de automatizar o fluxo.

#### Scenario: Cancelamento com pagamento existente

- **WHEN** uma edição é cancelada e há pagamentos confirmados
- **THEN** o sistema preserva o pagamento e registra a necessidade de tratamento financeiro
- **AND** não escolhe automaticamente crédito ou reembolso sem política aprovada
