# Grupos e associações

## Purpose

Definir grupos como tenants independentes, associações e configurações operacionais próprias.

## Requirements

### Requirement: Grupo como limite de tenant

O sistema MUST tratar cada grupo como unidade independente de membros, edições, locais, configurações financeiras e dados.

#### Scenario: Isolamento de dados

- **WHEN** usuário consulta dados de um grupo
- **THEN** sistema retorna somente dados para os quais possui autorização válida naquele grupo

### Requirement: Associação única por pessoa e grupo

O sistema MUST impedir mais de uma associação para o mesmo par pessoa/grupo.

#### Scenario: Associação duplicada

- **WHEN** operação tenta criar associação duplicada
- **THEN** rejeita a duplicidade ou retorna associação existente de forma idempotente

### Requirement: Papéis de associação

O sistema MUST suportar OWNER, ADMIN e MEMBER no escopo do grupo.

#### Scenario: Papel não é global

- **WHEN** pessoa é ADMIN em um grupo
- **THEN** não recebe privilégios administrativos em outro grupo

### Requirement: Configurações do participante por grupo

O sistema MUST manter preferências como posse de colete no escopo do membership.

#### Scenario: Preferência de colete

- **WHEN** pessoa informa que possui colete próprio em um grupo
- **THEN** a configuração vale somente naquele grupo

### Requirement: Múltiplos locais e local padrão

O sistema MUST permitir cadastrar múltiplos locais por grupo e marcar um como padrão.

#### Scenario: Local padrão para nova edição

- **WHEN** nova edição é criada sem seleção explícita de local
- **THEN** utiliza o local padrão vigente
- **AND** alterações futuras do local padrão não modificam edições existentes

### Requirement: Configuração de recebimento Pix por grupo

O sistema MUST permitir que administradores autorizados configurem dados de recebimento Pix estático do próprio grupo para o MVP.

#### Scenario: Participante consulta dados Pix

- **WHEN** participante LINE possui pagamento pendente em edição do grupo
- **THEN** consulta chave Pix, titular, instruções e QR Code estático opcional daquele grupo
- **AND** não acessa configurações financeiras privadas de outro grupo

### Requirement: Políticas operacionais configuráveis

O sistema MUST permitir configurar por grupo capacidade por categoria, prazo de reserva, janela de check-in, política de ausência, política de cancelamento e prazo de decisão entre crédito/reembolso em cancelamento de edição.

#### Scenario: Configuração de check-in

- **WHEN** grupo define antecedência de check-in
- **THEN** edições do grupo utilizam a janela configurada, respeitando snapshots e exceções da edição

#### Scenario: Configuração de reserva

- **WHEN** grupo define prazo de reserva
- **THEN** novas reservas utilizam o prazo configurado e persistem seu expires_at
