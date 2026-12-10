# Inscrições e fila de espera

## Purpose

Definir a reserva de vagas, a inscrição por edição e a fila de espera, com integridade sob concorrência.

## Requirements

### Requirement: Papel de participação por edição

O sistema MUST registrar o papel efetivo da pessoa em cada inscrição, incluindo LINE ou GOALKEEPER, sem inferi-lo como atributo global obrigatório do perfil.

#### Scenario: Papel variável

- **WHEN** uma pessoa participa como LINE em uma edição e GOALKEEPER em outra
- **THEN** cada inscrição mantém seu próprio papel

### Requirement: Controle de capacidade sem overbooking

O sistema MUST garantir que reservas e inscrições que ocupam vagas não excedam a capacidade configurada para cada papel, mesmo sob requisições concorrentes.

#### Scenario: Duas requisições para a última vaga

- **WHEN** duas pessoas tentam reservar simultaneamente a última vaga da mesma categoria
- **THEN** no máximo uma operação obtém a vaga
- **AND** a outra operação recebe resultado consistente de indisponibilidade ou fila

### Requirement: Reserva temporária

O sistema MUST suportar prazo configurável para reservas temporárias.

#### Scenario: Reserva expirada

- **WHEN** o prazo de uma reserva termina sem o evento que a mantém válida
- **THEN** o sistema libera a vaga de forma idempotente
- **AND** permite que a fila de espera seja processada

### Requirement: Comprovante sob análise

O envio de comprovante dentro do prazo de reserva MUST poder manter a inscrição em análise, sem ser interpretado como confirmação de pagamento.

#### Scenario: Comprovante enviado

- **WHEN** o participante envia comprovante dentro do prazo
- **THEN** a inscrição pode passar para análise administrativa
- **AND** o pagamento permanece não confirmado até validação

### Requirement: Fila de espera

O sistema MUST manter fila de espera para categorias com capacidade esgotada e MUST controlar a ordem e a oferta de vagas conforme política do grupo.

#### Scenario: Vaga liberada

- **WHEN** uma vaga se torna disponível
- **THEN** o sistema oferece a vaga ao próximo participante elegível conforme a política vigente
- **AND** impede que a mesma vaga seja oferecida simultaneamente a mais de uma pessoa

### Requirement: Oferta temporária

O sistema MUST suportar prazo configurável para uma oferta de vaga.

#### Scenario: Oferta expirada

- **WHEN** o prazo da oferta termina sem aceite
- **THEN** a oferta expira de forma idempotente
- **AND** o sistema pode oferecer a vaga ao próximo participante elegível

### Requirement: Inscrição única por pessoa e edição

O sistema MUST impedir que a mesma pessoa mantenha inscrições concorrentes incompatíveis na mesma edição.

#### Scenario: Tentativa duplicada

- **WHEN** uma pessoa tenta criar outra inscrição para a mesma edição
- **THEN** o sistema rejeita a duplicidade ou retorna o registro existente de forma idempotente
