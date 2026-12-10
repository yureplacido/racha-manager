# Modelo de domínio

Modelo conceitual para orientar especificações e implementação. Não é um schema SQL definitivo.

## Contextos e entidades

### Identity

- **UserProfile:** identidade global (UUID, nome, telefone, email opcional, avatar).
- Autenticação é delegada ao Supabase Auth.

### Groups

- **RachaGroup:** raiz de tenant e dona das configurações.
- **RachaMembership:** vínculo pessoa/grupo, com papel OWNER, ADMIN ou MEMBER.
- **MemberSettings:** preferências do membro naquele grupo, incluindo posse de colete.
- **GroupPaymentSettings:** chave Pix estática, tipo da chave, titular, instruções e QR Code opcional. Dados de recebimento são privados e acessíveis somente a administradores autorizados e participantes que precisam pagar.

### Scheduling

- **ScheduleRule:** recorrência configurada pelo grupo.
- **RachaLocation:** local cadastrado; um local pode ser marcado como padrão.
- **RachaSession:** edição concreta com data/hora, local, capacidades, valores e snapshot das regras relevantes.
- A geração recorrente mantém uma janela móvel de 30 dias. Exceções afetam apenas a edição concreta.

### Participation

- **Registration:** inscrição de um membro em uma edição, com papel LINE ou GOALKEEPER, status, valor devido e timestamps.
- **Reservation:** prazo da reserva de vaga, com expires_at e motivo de manutenção/expiração.
- **WaitlistEntry:** posição cronológica em fila independente por categoria.
- A promoção da fila cria reserva temporária para LINE; GOALKEEPER é confirmado automaticamente se houver capacidade.

### Finance

- **Payment:** obrigação/pagamento associado à inscrição, com valor, método, estado, origem da confirmação e referência do provedor quando aplicável.
- **PaymentProof:** cada arquivo enviado como comprovante, com storage_key, submitted_at gerado no servidor, número da tentativa e estado de revisão.
- **PaymentReview:** decisão de aprovação/rejeição, ator, timestamp e justificativa.
- **PaymentProvider:** porta de integração independente do provedor. Implementação inicial MANUAL_PIX; futuro adaptador de Pix dinâmico.
- **PaymentProviderEvent:** evento externo com chave idempotente provider + event_id.
- **FinancialTransaction:** ledger imutável do grupo para entradas, saídas, créditos, reembolsos e ajustes.
- **ParticipantCredit:** saldo/lançamentos de crédito pertencentes ao participante no contexto do grupo; deve ser rastreável no ledger.
- **OutboxEvent:** evento persistido na mesma transação da alteração de domínio, para entrega assíncrona confiável.

### Attendance

- **CheckIn:** presença registrada para uma inscrição, com timestamp, origem (participante/admin) e ator quando manual.
- **AttendancePolicy:** janela de check-in e comportamento configurável para ausência e liberação de vaga.

### Notifications and audit

- **Notification:** mensagem interna, destinatário, canal, estado de leitura e referência ao evento.
- **NotificationDelivery:** tentativas de entrega por email e resultado.
- **SessionChange:** histórico de cancelamento, reagendamento e alteração de local.
- Ações financeiras, administrativas, check-ins manuais e alterações de configuração devem ser auditáveis.

## Relacionamentos conceituais

```mermaid
erDiagram
  USER_PROFILE ||--o{ RACHA_MEMBERSHIP : joins
  RACHA_GROUP ||--o{ RACHA_MEMBERSHIP : contains
  RACHA_GROUP ||--o{ RACHA_SESSION : schedules
  RACHA_GROUP ||--o{ RACHA_LOCATION : owns
  RACHA_GROUP ||--|| GROUP_PAYMENT_SETTINGS : configures
  RACHA_SESSION ||--o{ REGISTRATION : receives
  RACHA_MEMBERSHIP ||--o{ REGISTRATION : makes
  REGISTRATION ||--o| PAYMENT : has
  PAYMENT ||--o{ PAYMENT_PROOF : evidences
  PAYMENT ||--o{ PAYMENT_REVIEW : reviewed
  RACHA_SESSION ||--o{ WAITLIST_ENTRY : queues
  REGISTRATION ||--o| CHECK_IN : attends
  RACHA_GROUP ||--o{ FINANCIAL_TRANSACTION : records
  RACHA_GROUP ||--o{ NOTIFICATION : sends
  RACHA_SESSION ||--o{ SESSION_CHANGE : tracks
```

## Invariantes

- UNIQUE(group_id, user_id) em membership.
- Uma pessoa não pode manter inscrições incompatíveis duplicadas na mesma edição.
- Papel LINE/GOALKEEPER pertence à inscrição.
- Reservas e inscrições que ocupam vaga nunca excedem a capacidade por categoria.
- Reserva expirada, promoção da fila e confirmação de pagamento são operações idempotentes.
- Timestamp oficial de comprovante é gerado no servidor/banco, nunca aceito do dispositivo.
- O primeiro comprovante enviado dentro do prazo define a prioridade temporal; aprovações administrativas posteriores não alteram essa ordem.
- No máximo três comprovantes por inscrição; cada rejeição abre prazo de correção de 30 minutos.
- A confirmação de pagamento é um caso de uso único, independente de confirmação manual ou webhook.
- Ledger é append-only; estorno/crédito/ajuste não apaga transação original.
- Eventos de provedor são únicos por provider + event_id.
- Entidades tenant-scoped devem impedir referências cruzadas por constraints e RLS.

## Observações de modelagem

- Não usar o timestamp de aprovação como critério de prioridade.
- Uma tentativa de comprovante é distinta de uma cobrança; corrigir comprovante não cria nova cobrança.
- O envio de comprovante dentro do prazo mantém a reserva em análise, mas não transforma o pagamento em PAID.
- A política de ausência por falta de check-in é configuração do grupo.
- Regras do grupo piloto devem ser persistidas como configuração/snapshot, não como constantes globais.
