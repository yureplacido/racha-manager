# Roadmap

Roadmap orientativo, sem compromisso de prazo. Mudanças de escopo devem ser especificadas via OpenSpec.

## Fase 0 — Fundação

- [x] Repositório e documentação inicial.
- [x] Decisões centrais de produto do piloto consolidadas.
- [ ] Validar OpenSpec CLI e fluxo de trabalho local.
- [ ] Definir frameworks, organização dos projetos e hospedagem.
- [ ] Definir ambientes, CI, segredos e estratégia de deploy.

## Fase 1 — Fundação do domínio

- Identidade e perfil.
- Grupos, memberships e permissões.
- Configurações do grupo, incluindo chave Pix e regras.
- Locais múltiplos e local padrão.
- Recorrência com geração de edições para janela móvel de 30 dias.
- Edições concretas, exceções e auditoria.

## Fase 2 — Inscrições e presença

- Capacidades independentes LINE/GOALKEEPER.
- Reserva LINE de 30 minutos.
- Upload e histórico de comprovantes, prioridade pelo primeiro envio e revisão administrativa.
- Até três envios por inscrição, com janela de correção de 30 minutos após rejeição.
- Confirmação automática de goleiros.
- Fila FIFO independente e promoção automática.
- Check-in obrigatório com janela e política de ausência configuráveis.

## Fase 3 — Financeiro manual

- Pix estático configurado por grupo.
- Comprovantes privados PDF/imagem.
- Aprovação/rejeição manual.
- Caso de uso único ConfirmPayment e ledger imutável.
- Créditos e reembolsos rastreáveis.
- Política de cancelamento de edição e cancelamento individual.

## Fase 4 — Operação e comunicação

- Notificações internas e email.
- Reagendamento sem reconfirmação, mudança de local e cancelamento.
- Relatórios básicos e histórico administrativo.
- Segurança, observabilidade, acessibilidade e experiência mobile.

## Fase 5 — Automação financeira

- Adaptador de Pix dinâmico.
- Cobranças individuais, QR Code dinâmico e webhooks.
- Idempotência, reconciliação e tratamento de eventos atrasados.
- Evolução de onboarding financeiro por grupo, conforme suporte do provedor.

## Critérios de qualidade

Funcionalidade só é considerada pronta quando regras de domínio, persistência, autorização, isolamento multi-tenant, concorrência, auditoria, observabilidade e testes relevantes estiverem cobertos. Roadmap não autoriza implementação de decisões ainda não aprovadas.
