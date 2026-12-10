# Pagamentos e financeiro

## Purpose

Definir cobranças e pagamentos, comprovantes, confirmação manual no MVP, futura integração Pix, créditos e ledger financeiro.

## Requirements

### Requirement: Precisão monetária

O sistema MUST representar valores monetários sem ponto flutuante binário, usando centavos inteiros ou decimal exato.

#### Scenario: Cálculo de valor devido

- **WHEN** sistema calcula ou persiste valor
- **THEN** mantém exatidão em operações e serializações

### Requirement: Configuração Pix estático por grupo

O MVP MUST permitir que cada grupo configure chave Pix estática, tipo da chave, titular, instruções e QR Code estático opcional.

#### Scenario: Participante consulta instruções

- **WHEN** participante possui inscrição LINE com pagamento pendente
- **THEN** visualiza os dados Pix configurados para aquele grupo
- **AND** não visualiza dados financeiros privados de outros grupos

### Requirement: Comprovante não confirma pagamento

O sistema MUST distinguir upload de comprovante de confirmação financeira.

#### Scenario: Comprovante recebido

- **WHEN** participante envia PDF ou imagem dentro do prazo de reserva
- **THEN** arquivo é armazenado em bucket privado
- **AND** timestamp é gerado pelo backend
- **AND** pagamento passa para análise
- **AND** inscrição permanece reservada
- **AND** pagamento não passa para PAID automaticamente

### Requirement: Histórico de comprovantes e limite de tentativas

O sistema MUST preservar cada comprovante enviado e permitir no máximo três tentativas totais por inscrição.

#### Scenario: Comprovante rejeitado

- **WHEN** administrador rejeita comprovante
- **THEN** registra ator, timestamp e motivo
- **AND** abre prazo de 30 minutos para nova tentativa se ainda houver tentativas
- **AND** preserva arquivo e revisão anteriores

### Requirement: Confirmação de pagamento independente do provedor

O sistema MUST oferecer um único caso de uso de domínio para confirmar pagamento, independente da origem manual ou automática.

#### Scenario: Aprovação manual no MVP

- **WHEN** administrador autorizado aprova comprovante
- **THEN** o fluxo ConfirmPayment marca pagamento PAID
- **AND** confirma inscrição
- **AND** registra lançamento de entrada no ledger uma única vez
- **AND** gera evento para notificações

#### Scenario: Confirmação por webhook futuro

- **WHEN** provedor Pix envia evento autêntico de pagamento confirmado
- **THEN** adaptador valida o evento e invoca o mesmo fluxo ConfirmPayment
- **AND** não é necessário alterar regras de inscrição ou ledger

### Requirement: Adaptador de provedor

O sistema MUST isolar integração de pagamento atrás de uma porta PaymentProvider.

#### Scenario: Troca de implementação

- **WHEN** configuração muda de MANUAL_PIX para provedor Pix automático habilitado
- **THEN** fluxo de inscrição, confirmação de domínio, ledger e notificações permanecem os mesmos
- **AND** somente a implementação/adaptação de cobrança e confirmação muda

### Requirement: Idempotência de eventos externos

Integrações MUST processar eventos por provider + event_id de forma idempotente.

#### Scenario: Webhook duplicado ou fora de ordem

- **WHEN** provedor reenvia evento ou envia evento fora de ordem
- **THEN** não duplica pagamento, confirmação ou lançamento
- **AND** sistema consulta/reconcilia estado externo quando necessário

### Requirement: Ledger imutável

O sistema MUST manter lançamentos auditáveis e imutáveis para pagamentos, pagamentos a goleiros, despesas, créditos, reembolsos e ajustes.

#### Scenario: Correção de lançamento

- **WHEN** lançamento confirmado precisa ser corrigido
- **THEN** cria transação compensatória
- **AND** preserva original

### Requirement: Cancelamento de edição com escolha do participante

O sistema MUST permitir que participante com pagamento confirmado escolha crédito ou reembolso dentro do prazo configurado.

#### Scenario: Prazo termina sem escolha

- **WHEN** participante não registra decisão até o fim do prazo
- **THEN** sistema converte o valor em crédito automaticamente
- **AND** operação é idempotente e preserva pagamento original

### Requirement: Cancelamento individual e crédito condicionado

O sistema MUST suportar a política configurável de cancelamento individual.

#### Scenario: Vaga preenchida após cancelamento

- **WHEN** participante cancela dentro do prazo e outro participante ocupa a vaga
- **THEN** sistema concede crédito conforme política do grupo
- **AND** registra lançamento rastreável

#### Scenario: Vaga não preenchida

- **WHEN** vaga liberada não é ocupada
- **THEN** não concede crédito automático segundo padrão do grupo piloto
