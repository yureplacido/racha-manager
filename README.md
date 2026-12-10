# Racha Manager

Plataforma multi-tenant para organizar rachas de futebol: grupos, edições, inscrições, vagas, fila de espera, pagamentos, check-in, notificações e caixa.

> **Status:** descoberta e especificação do MVP consolidadas. A implementação de aplicação ainda não começou; decisões de produto aprovadas estão registradas em `docs/` e `openspec/specs/`.

## Objetivos do produto

- Permitir que cada grupo configure sua operação, agenda, capacidade, valores e regras.
- Gerenciar inscrições com controle concorrente de vagas e fila de espera.
- Dar transparência ao processo de pagamento e à movimentação do caixa.
- Reduzir o trabalho manual de administradores e a dependência de listas no WhatsApp.
- Preservar histórico de edições, pagamentos, cancelamentos e alterações.

## Escopo do MVP

1. Identidade e perfil de participante.
2. Grupos, membros e permissões.
3. Locais múltiplos, local padrão e geração recorrente de edições para os próximos 30 dias.
4. Inscrições LINE/GOALKEEPER, reserva temporária, comprovantes e fila automática.
5. Pix estático por grupo e confirmação manual de pagamentos.
6. Check-in obrigatório e política de ausência configurável.
7. Caixa com lançamentos auditáveis, créditos e reembolsos registrados.
8. Notificações internas e por email.
9. Reagendamento, cancelamento e histórico de alterações.

Integração Pix dinâmica, webhook e conciliação automática ficam para evolução posterior. O domínio de pagamento já deve estar preparado para essa substituição por meio de adaptador.

## Arquitetura inicial

- TypeScript no frontend e backend.
- Supabase como plataforma de dados e serviços gerenciados (PostgreSQL, Auth, Storage e Realtime quando aplicável).
- API de domínio dedicada para operações transacionais e regras de negócio.
- Projetos de frontend e backend separados.
- OpenSpec para Spec-Driven Development (SDD).

Frameworks, hospedagem, organização física, CI e estratégia de deploy ainda precisam de ADRs próprios. Não os presuma durante a implementação.

## Documentação

- [Visão do produto](docs/product/vision.md)
- [Requisitos](docs/product/requirements.md)
- [Roadmap](docs/product/roadmap.md)
- [Contexto do sistema](docs/architecture/system-context.md)
- [Modelo de domínio](docs/architecture/domain-model.md)
- [Segurança](docs/architecture/security.md)
- [Regras de negócio](docs/business-rules/)
- [Decisões arquiteturais](docs/adr/)
- [OpenSpec](openspec/)

## Desenvolvimento orientado a especificações

Antes de implementar uma mudança:

1. Leia este README, `AGENTS.md` e as especificações relevantes.
2. Explore ambiguidades e impactos.
3. Proponha a mudança em OpenSpec.
4. Revise requisitos, desenho e tarefas com o responsável pelo produto.
5. Implemente somente após aprovação.
6. Execute testes, verificações de segurança e atualização documental.
7. Arquive a mudança e sincronize as especificações de referência.

Consulte [CONTRIBUTING.md](CONTRIBUTING.md).

## Princípios

- Multi-tenancy desde o desenho inicial.
- Regras configuráveis por grupo; não codificar regras do piloto como universais.
- Integridade transacional acima de conveniência de interface.
- Dinheiro representado em centavos inteiros; nunca usar ponto flutuante.
- Histórico financeiro e de auditoria não deve ser apagado ou sobrescrito.
- Segurança por padrão e isolamento entre grupos.
- Decisões explícitas: não preencher lacunas de negócio com suposições.
