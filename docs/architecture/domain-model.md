# Modelo de domínio inicial

Este é um modelo conceitual, não um schema SQL definitivo. Nomes podem evoluir durante a especificação detalhada.

## Contextos e entidades

### Identity

- **UserProfile:** identidade global da pessoa (UUID, nome, telefone, email opcional, avatar).
- Autenticação é delegada ao Supabase Auth; dados de perfil não devem duplicar segredos de autenticação.

### Groups

- **RachaGroup:** tenant e raiz de isolamento.
- **RachaMembership:** vínculo entre pessoa e grupo, com papel `OWNER`, `ADMIN` ou `MEMBER` e estado da associação.
- **MemberSettings:** configurações do participante naquele grupo, como possui colete próprio e preferências. Não deve conter um papel global imutável de goleiro/linha.

### Scheduling

- **ScheduleRule:** regra de recorrência usada para sugerir/gerar ocorrências.
- **RachaLocation:** local cadastrado pelo grupo, quando adotado.
- **RachaSession:** edição concreta, com data/hora, local, capacidades, estado e snapshot das condições relevantes.
- Uma edição pode apontar para um local cadastrado ou registrar um local avulso, conforme decisão de produto.

### Participation

- **Registration:** inscrição de um membro em uma edição, com papel efetivo naquela edição (`LINE` ou `GOALKEEPER`), estado, valor devido e timestamps relevantes.
- **WaitlistEntry:** posição/fila de espera por edição e categoria.
- **Reservation/Offer:** controle do prazo da reserva temporária ou da oferta de vaga. Pode ser modelado como estado e timestamps da inscrição ou entidade própria; decidir no desenho detalhado.

### Finance

- **Payment:** informação sobre pagamento, método, valor, estado, comprovante e validação.
- **FinancialTransaction:** lançamento imutável no caixa do grupo.
- **PaymentProviderEvent:** registro idempotente de eventos recebidos de provedor futuro.
- **OutboxEvent:** publicação confiável de efeitos externos após commit, quando necessário.

### Audit

- **SessionChange:** histórico de cancelamento, reagendamento e alteração de local, incluindo estado anterior/novo, ator, motivo e data.
- Eventos administrativos e financeiros devem ter trilha auditável.

## Relacionamentos conceituais

```mermaid
erDiagram
  USER_PROFILE ||--o{ RACHA_MEMBERSHIP : joins
  RACHA_GROUP ||--o{ RACHA_MEMBERSHIP : contains
  RACHA_MEMBERSHIP ||--o| MEMBER_SETTINGS : configures
  RACHA_GROUP ||--o{ RACHA_SESSION : schedules
  RACHA_GROUP ||--o{ RACHA_LOCATION : owns
  RACHA_SESSION ||--o{ REGISTRATION : receives
  RACHA_MEMBERSHIP ||--o{ REGISTRATION : makes
  REGISTRATION ||--o{ PAYMENT : settles
  RACHA_SESSION ||--o{ WAITLIST_ENTRY : queues
  RACHA_GROUP ||--o{ FINANCIAL_TRANSACTION : records
  RACHA_SESSION ||--o{ SESSION_CHANGE : tracks
```

## Invariantes importantes

- Uma associação por par grupo/pessoa: `UNIQUE(group_id, user_id)`.
- Uma inscrição ativa por par edição/associação, respeitando a política definida: `UNIQUE(session_id, membership_id)` ou índice parcial equivalente.
- Papel de participação pertence à inscrição/edição.
- Toda entidade pertencente a um grupo deve carregar ou derivar inequivocamente seu `group_id`.
- Uma edição não pode exceder capacidade por categoria.
- Uma mesma pessoa não pode ocupar simultaneamente duas vagas na mesma edição.
- Lançamentos financeiros confirmados são imutáveis; ajustes são compensatórios.
- Eventos externos de pagamento são idempotentes por provedor e identificador do evento.

## Observação

O desenho físico deve validar chaves estrangeiras compostas e constraints para impedir referências cruzadas entre grupos, além de RLS. Não basta filtrar por `group_id` na interface.
