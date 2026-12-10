# Grupos e associações

## Purpose

Definir grupos como tenants independentes e as associações entre pessoas e grupos.

## Requirements

### Requirement: Grupo como limite de tenant

O sistema MUST tratar cada grupo como uma unidade independente de configuração, membros, edições e dados financeiros.

#### Scenario: Isolamento de dados

- **WHEN** um usuário autenticado consulta dados de um grupo
- **THEN** o sistema retorna apenas dados para os quais ele possui autorização válida naquele grupo

### Requirement: Associação única por pessoa e grupo

O sistema MUST impedir mais de uma associação para o mesmo par pessoa/grupo.

#### Scenario: Associação duplicada

- **WHEN** uma operação tenta criar uma segunda associação para a mesma pessoa no mesmo grupo
- **THEN** a operação é rejeitada ou retorna a associação existente de forma idempotente

### Requirement: Papéis de associação

O sistema MUST suportar papéis de associação no escopo do grupo, incluindo OWNER, ADMIN e MEMBER, sujeitos à política de permissões.

#### Scenario: Papel não é global

- **WHEN** uma pessoa possui papel administrativo em um grupo
- **THEN** esse papel não concede privilégios em outro grupo

### Requirement: Configurações do participante por grupo

O sistema MUST permitir configurações específicas da relação entre pessoa e grupo, sem transformar essas preferências em atributos globais da pessoa.

#### Scenario: Preferência de colete

- **WHEN** uma pessoa informa que possui colete próprio em um grupo
- **THEN** essa configuração vale apenas para aquele grupo
