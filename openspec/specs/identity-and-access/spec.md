# Identidade e acesso

## Purpose

Definir identidade global, autenticação e autorização contextual por grupo.

## Requirements

### Requirement: Identidade global da pessoa

O sistema MUST manter uma identidade global por pessoa, independente dos grupos dos quais participa.

#### Scenario: Pessoa participa de mais de um grupo

- **WHEN** uma pessoa é membro de dois ou mais grupos
- **THEN** sua identidade global permanece única
- **AND** suas associações e permissões são avaliadas separadamente em cada grupo

### Requirement: Perfil separado de autenticação

O sistema MUST separar os dados de perfil dos mecanismos e segredos de autenticação.

#### Scenario: Atualização de perfil

- **WHEN** uma pessoa atualiza nome ou avatar
- **THEN** os dados de perfil são atualizados sem expor ou alterar credenciais de autenticação

### Requirement: Autorização contextual por grupo

O sistema MUST verificar a associação e a permissão do usuário no contexto do grupo para cada operação protegida.

#### Scenario: Acesso cruzado entre grupos

- **WHEN** um membro do grupo A tenta consultar ou alterar um recurso privado do grupo B sem associação/permissão
- **THEN** o sistema MUST negar a operação
- **AND** MUST NOT revelar dados do recurso protegido

### Requirement: Papéis administrativos por grupo

O sistema MUST permitir que uma pessoa tenha papéis diferentes em grupos diferentes.

#### Scenario: Administrador em um grupo e participante em outro

- **WHEN** uma pessoa é ADMIN no grupo A e MEMBER no grupo B
- **THEN** ela pode executar ações administrativas apenas no grupo A

### Requirement: Telefone como identificador de contato

O perfil MUST suportar telefone como identificador de contato. A autenticação por telefone/OTP é a direção pretendida, mas a política de autenticação deve ser validada antes da implementação.

#### Scenario: Telefone não é chave interna

- **WHEN** o telefone de uma pessoa é alterado
- **THEN** a identidade interna da pessoa permanece estável
