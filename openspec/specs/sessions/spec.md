# Edições e agenda

## Purpose

Definir edições concretas de racha, sua publicação e seu ciclo de vida.

## Requirements

### Requirement: Edição concreta

O sistema MUST representar cada ocorrência como uma edição independente, com data, horário, estado, capacidade e local.

#### Scenario: Ocorrência recorrente

- **WHEN** uma regra de agenda gera uma ocorrência
- **THEN** o sistema cria uma edição concreta que pode ser alterada sem modificar retroativamente outras ocorrências

### Requirement: Configuração de capacidade por papel

O sistema MUST permitir capacidade configurável por edição e por papel de participação quando aplicável.

#### Scenario: Capacidades independentes

- **WHEN** uma edição define capacidades distintas para LINE e GOALKEEPER
- **THEN** o controle de vagas considera cada capacidade separadamente

### Requirement: Alterações auditáveis

O sistema MUST preservar histórico de cancelamento, reagendamento e mudança de local, incluindo ator, timestamp, motivo e valores anteriores/novos relevantes.

#### Scenario: Reagendamento

- **WHEN** um administrador altera a data ou horário de uma edição
- **THEN** o sistema registra a alteração sem apagar a data/horário anteriores
- **AND** mantém as inscrições e pagamentos existentes até que uma política aprovada determine outra ação

### Requirement: Cancelamento preserva histórico

O sistema MUST impedir novas inscrições em uma edição cancelada e MUST preservar inscrições e pagamentos já registrados.

#### Scenario: Edição cancelada

- **WHEN** uma edição é cancelada
- **THEN** novas inscrições e promoções da fila são bloqueadas
- **AND** os registros existentes permanecem consultáveis por usuários autorizados

### Requirement: Mudança de local

O sistema MUST permitir registrar mudança de local sem apagar o local anterior do histórico.

#### Scenario: Local alterado

- **WHEN** um administrador altera o local de uma edição
- **THEN** a edição passa a indicar o novo local
- **AND** a alteração fica registrada para auditoria

### Requirement: Política de reconfirmação após reagendamento

A política de reconfirmação dos participantes após reagendamento MUST permanecer configurável ou explicitamente definida antes da implementação do fluxo. Nenhum comportamento implícito deve ser assumido.

#### Scenario: Reagendamento com política não definida

- **WHEN** a política de reconfirmação ainda não foi aprovada
- **THEN** a implementação não deve presumir cancelamento ou confirmação automática das inscrições
