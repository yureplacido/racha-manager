# Regras de negócio — pagamentos e caixa

## Princípios

- Valor devido, pagamento informado, pagamento validado e lançamento de caixa são estados/conceitos diferentes.
- Upload de comprovante não confirma recebimento.
- Valores monetários são armazenados em centavos inteiros ou tipo decimal exato.
- Lançamentos financeiros confirmados são imutáveis.
- Correções são feitas por transações compensatórias, preservando auditoria.

## MVP — conferência manual

1. Sistema apresenta valor devido para a inscrição.
2. Participante registra pagamento e, opcionalmente/obrigatoriamente conforme configuração, envia comprovante.
3. Administrador confere a transação fora do sistema bancário e aprova ou rejeita.
4. Aprovação registra a confirmação e gera o lançamento correspondente no caixa, de forma transacional/idempotente.
5. Rejeição registra ator, timestamp e motivo; o fluxo de correção ou liberação da vaga será definido.

## Grupo piloto — exemplo

- Jogador de linha com colete próprio paga R$ 12,00.
- Jogador de linha sem colete próprio paga R$ 13,00.
- O adicional de R$ 1,00 contribui para a lavagem dos coletes coletivos.
- Goleiros recebem R$ 20,00 por edição, pagos com recursos do caixa.
- O caixa também financia bolas, cartões, apitos e outros insumos.

O sistema deve registrar a finalidade do adicional e permitir rastreabilidade. A política contábil exata de segregação/reserva desse R$ 1,00 ainda não foi decidida.

## Tipos de lançamento candidatos

- `PLAYER_PAYMENT`
- `GOALKEEPER_PAYOUT`
- `EXPENSE`
- `REFUND`
- `CREDIT`
- `ADJUSTMENT`

O catálogo final e as regras de saldo serão definidos na especificação financeira.

## Cancelamentos e reembolsos

A política de pagamento já realizado quando uma edição é cancelada está pendente. O sistema deve suportar rastreabilidade para crédito, reembolso ou decisão administrativa, mas não escolher automaticamente uma política antes de aprovação do produto.

## Pix automático — evolução futura

- Criar cobrança no provedor.
- Persistir referência externa e estado.
- Validar autenticidade de webhooks.
- Garantir idempotência por `provider + event_id`.
- Tratar eventos duplicados, fora de ordem e atrasados.
- Não confiar exclusivamente no redirect do navegador.
- Reconciliar estado local com o provedor.
- Usar outbox para efeitos externos que precisem ser publicados após commit.

## Acesso

- Participante consulta apenas suas cobranças e pagamentos, além de informações públicas do grupo/edição.
- Administradores financeiros autorizados consultam movimentações do grupo.
- Alterações manuais precisam registrar autor, data, motivo e referência.
