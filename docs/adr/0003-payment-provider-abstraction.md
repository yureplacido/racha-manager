# ADR-0003 — Confirmação de pagamento independente do provedor

- **Status:** Aceito.
- **Data:** 2026-12-10

## Contexto

O MVP precisa registrar pagamentos sem adicionar imediatamente uma integração financeira paga. O grupo já possui uma chave Pix estática e a confirmação inicial será feita por um administrador após analisar o comprovante enviado pelo participante. A evolução desejada é oferecer uma experiência semelhante a checkout de delivery, com cobrança Pix individual e confirmação automática por webhook.

A implementação não deve obrigar a reescrever inscrições, caixa, notificações ou regras de negócio quando o provedor automático for introduzido.

## Decisão

- O MVP utilizará Pix estático configurado por grupo: tipo e valor da chave, titular, instruções e QR Code estático opcional.
- Participante LINE envia PDF ou imagem do comprovante; o arquivo fica em Storage privado.
- O administrador autorizado aprova ou rejeita o comprovante.
- O domínio terá uma porta `PaymentProvider`, com implementação inicial `ManualPixProvider`.
- A confirmação será centralizada no caso de uso `ConfirmPayment`, independente de confirmação manual ou evento de provedor.
- A futura integração implementará um adaptador para cobrança Pix dinâmica e webhooks, sem alterar o caso de uso de confirmação, o ledger ou a máquina de estados de inscrição.
- Eventos externos serão autenticados, validados quanto a valor e referência, idempotentes por provedor/evento e reconciliáveis.
- A publicação de notificações e outros efeitos externos utilizará outbox transacional.

## Consequências

- O MVP não exige conta central da plataforma nem movimenta recursos pela Integrity Labs.
- Cada grupo informa a própria chave Pix de recebimento.
- O comprovante é evidência, não confirmação bancária.
- A modelagem mantém referência externa opcional para suportar provedores futuros.
- A mudança de provedor deve ser uma configuração operacional controlada, não uma alteração arbitrária feita pelo cliente.
- Tarifas, onboarding e requisitos de cada provedor serão avaliados antes de ativar Pix automático em produção.

## Fora desta decisão

- Escolha definitiva de provedor automático.
- Taxa de conveniência ou monetização da plataforma.
- Intermediação de valores entre grupos.
- Automatização bancária de reembolsos no MVP.
