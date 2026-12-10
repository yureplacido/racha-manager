# Edições, agenda e presença

## Purpose

Definir edições concretas, geração recorrente, locais, reagendamento, cancelamento e check-in.

## Requirements

### Requirement: Edição concreta independente

O sistema MUST representar cada ocorrência como edição independente, com data, horário, local, capacidade, regras snapshot e estado.

#### Scenario: Ocorrência recorrente gerada

- **WHEN** a rotina de recorrência gera uma ocorrência dentro da janela de 30 dias
- **THEN** cria uma edição concreta
- **AND** alterações posteriores nessa edição não modificam outras ocorrências nem a regra recorrente

### Requirement: Geração recorrente em janela móvel

O sistema MUST manter edições geradas para os próximos 30 dias conforme a recorrência configurada pelo grupo.

#### Scenario: Rotina executada mais de uma vez

- **WHEN** a rotina de geração é executada novamente para o mesmo período
- **THEN** não cria edições duplicadas
- **AND** respeita exceções e edições já existentes

### Requirement: Locais cadastrados e local padrão

O sistema MUST permitir múltiplos locais cadastrados por grupo e um local padrão.

#### Scenario: Nova edição usa local padrão

- **WHEN** uma edição é gerada ou criada sem seleção explícita de local
- **THEN** recebe o local padrão vigente do grupo
- **AND** a alteração futura do local padrão não modifica essa edição

### Requirement: Mudança de local preserva participação

O sistema MUST preservar inscrições e pagamentos quando o local de uma edição é alterado.

#### Scenario: Local alterado

- **WHEN** administrador autorizado altera o local
- **THEN** registra local anterior, novo local, ator, motivo e timestamp
- **AND** mantém inscrições e pagamentos
- **AND** notifica os participantes

### Requirement: Reagendamento preserva inscrições

O sistema MUST manter inscrições e pagamentos existentes quando uma edição é reagendada.

#### Scenario: Participante não pode comparecer na nova data

- **WHEN** uma edição é reagendada
- **THEN** todas as inscrições existentes permanecem válidas sem exigir reconfirmação
- **AND** participante indisponível pode cancelar conforme política individual do grupo
- **AND** participantes são notificados

### Requirement: Cancelamento de edição preserva histórico

O sistema MUST bloquear novas inscrições e promoções da fila em edição cancelada, preservando registros.

#### Scenario: Edição cancelada com pagamentos confirmados

- **WHEN** uma edição é cancelada
- **THEN** o sistema solicita que cada participante escolha crédito ou reembolso dentro do prazo configurado
- **AND** converte em crédito os valores sem decisão ao fim do prazo
- **AND** não duplica crédito em reprocessamentos

### Requirement: Check-in obrigatório

O sistema MUST exigir check-in para participantes LINE e GOALKEEPER dentro da janela configurada.

#### Scenario: Check-in de jogador de linha

- **WHEN** participante LINE tenta fazer check-in
- **THEN** permite somente se inscrição estiver CONFIRMED e pagamento PAID

#### Scenario: Check-in de goleiro

- **WHEN** participante GOALKEEPER tenta fazer check-in
- **THEN** permite se inscrição estiver CONFIRMED, sem exigir pagamento

### Requirement: Janela de check-in configurável

O sistema MUST permitir configurar a antecedência de abertura e o encerramento do check-in por grupo.

#### Scenario: Configuração padrão do piloto

- **WHEN** grupo piloto utiliza configuração inicial
- **THEN** check-in abre 2 horas antes e fecha no horário de início da edição

### Requirement: Política de ausência configurável

O sistema MUST permitir que o grupo configure se ausência por falta de check-in será registrada automaticamente e se a vaga será liberada.

#### Scenario: Janela encerrada sem check-in

- **WHEN** participante não realiza check-in até o encerramento
- **THEN** sistema aplica a política configurada
- **AND** registra auditoria da ausência e eventual liberação
