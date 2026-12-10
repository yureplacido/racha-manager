# Regras de negócio — pagamentos e caixa

## Princípios

- Valor devido, comprovante enviado, revisão administrativa, pagamento confirmado e lançamento de caixa são conceitos distintos.
- Upload de comprovante nunca confirma pagamento automaticamente.
- Valores são armazenados em centavos inteiros ou decimal exato.
- Ledger é append-only: correções são lançamentos compensatórios.
- O domínio não deve depender do provedor ou do canal usado para confirmar pagamento.

## MVP — Pix estático e confirmação manual

1. Cada grupo configura sua chave Pix estática, tipo da chave, titular, instruções e, opcionalmente, QR Code estático.
2. O participante recebe os dados de pagamento referentes à sua inscrição.
3. Realiza o Pix fora da plataforma e envia comprovante PDF ou imagem.
4. Backend valida formato/tamanho, armazena o arquivo em bucket privado e registra timestamp do servidor.
5. Envio dentro do prazo de reserva muda Payment para UNDER_REVIEW; a inscrição permanece reservada.
6. Administrador autorizado aprova ou rejeita, informando motivo quando rejeitar.
7. Aprovação invoca o caso de uso único ConfirmPayment, que atualiza pagamento, inscrição e ledger de forma transacional/idempotente.
8. Rejeição abre até 30 minutos para correção, respeitando limite de 3 comprovantes totais por inscrição.

A chave Pix é informação de recebimento do grupo. O MVP não movimenta valores por uma conta central da plataforma.

## Abstração para integração futura

- Definir porta/interface PaymentProvider e implementação inicial ManualPixProvider.
- ConfirmPayment é independente do adaptador e da origem do evento.
- Futuro adaptador Pix dinâmico (por exemplo, Efí ou Asaas) cria cobrança individual e recebe webhook.
- A troca do provedor deve ocorrer por configuração do grupo/ambiente, sem alterar o fluxo de Registration, o ledger ou as notificações.
- Persistir provider, external_payment_id e referência de cobrança quando aplicável.
- Webhook deve validar autenticidade, escopo/tenant e valor/moeda, e processar provider + event_id idempotentemente.
- Não confiar em redirect ou estado informado pelo frontend.
- Tratar webhooks duplicados, fora de ordem e atrasados; consultar provedor/reconciliar antes de liberar reserva se houver dúvida sobre pagamento efetuado dentro do prazo.
- Usar outbox para efeitos externos após commit.

## Estados conceituais

Payment:
- PENDING: cobrança/valor aguardando pagamento.
- PROOF_SUBMITTED ou UNDER_REVIEW: comprovante recebido e aguardando análise.
- PAID: recebimento confirmado.
- REJECTED: comprovante rejeitado; pagamento ainda não confirmado e pode haver correção.
- EXPIRED: prazo de pagamento/correção encerrado.
- CANCELLED: obrigação cancelada.
- REFUNDED: valor devolvido.

A implementação pode separar estado da cobrança e estado de revisão em campos/entidades distintos para evitar ambiguidades.

Registration:
- PENDING_PAYMENT
- PAYMENT_UNDER_REVIEW
- CONFIRMED
- WAITLISTED
- EXPIRED
- CANCELLED

GOALKEEPER não cria cobrança de inscrição.

## Caixa e grupo piloto

- LINE com colete próprio paga R$ 12,00.
- LINE sem colete próprio paga R$ 13,00; adicional de R$ 1,00 ajuda a custear lavagem de coletes coletivos.
- Goleiro recebe R$ 20,00 por edição, pagos com recursos do caixa.
- Caixa financia bolas, cartões, apitos e outros insumos.
- Categorias de lançamento incluem PLAYER_PAYMENT, GOALKEEPER_PAYOUT, EXPENSE, REFUND, CREDIT e ADJUSTMENT.
- A aprovação de pagamento gera lançamento de entrada uma única vez.
- Crédito e reembolso são operações rastreáveis; nunca apagar o pagamento original.

## Cancelamento de edição com pagamento realizado

- Participante escolhe entre reembolso e crédito dentro de prazo configurável pelo grupo.
- Se não escolher até o fim do prazo, o valor é convertido automaticamente em crédito.
- A conversão automática deve ser idempotente.
- Reembolso exige operação rastreável; no MVP pode ser executado fora do sistema e marcado pelo administrador.
- Crédito fica disponível para inscrição futura no mesmo grupo, sujeito às regras do grupo.
- A política de cancelamento integral da edição é distinta da política de cancelamento individual.

## Acesso e segurança

- Participante consulta suas cobranças, comprovantes e créditos.
- Administradores financeiros autorizados consultam e revisam pagamentos do grupo.
- Comprovantes ficam em Storage privado; acesso por autorização e URLs assinadas de curta duração.
- Nunca registrar conteúdo de comprovantes, tokens ou segredos em logs.
