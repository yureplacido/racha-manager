# Racha Manager

Plataforma multi-tenant para organizar rachas de futebol: grupos, edições, inscrições, vagas, fila de espera, pagamentos e caixa.

> **Status:** descoberta e documentação inicial. Regras ainda em aberto estão identificadas como decisões pendentes; não devem ser tratadas como requisitos fechados.

## Objetivos do produto

- Permitir que cada grupo configure sua própria operação, agenda, capacidade, valores e regras.
- Gerenciar inscrições com controle concorrente de vagas e fila de espera.
- Dar transparência ao processo de pagamento e à movimentação do caixa.
- Reduzir o trabalho manual de administradores e a dependência de listas no WhatsApp.
- Preservar histórico de edições, pagamentos, cancelamentos e alterações.

## Escopo inicial (MVP)

1. Identidade e perfil de participante.
2. Grupos, membros e permissões.
3. Cadastro e publicação de edições.
4. Inscrição, reserva temporária, confirmação administrativa e fila de espera.
5. Registro manual de pagamentos e comprovantes.
6. Caixa básico com lançamentos auditáveis.
7. Notificações essenciais e histórico de alterações.

Integração Pix automática, conciliação bancária e automações avançadas ficam fora do primeiro corte, salvo decisão posterior.

## Arquitetura inicial

- TypeScript no frontend e backend.
- Supabase como plataforma de dados e serviços gerenciados (PostgreSQL, Auth, Storage e Realtime quando aplicável).
- API de domínio dedicada para operações transacionais e regras de negócio.
- Projetos de frontend e backend com limites explícitos; a organização física dos projetos será definida em uma decisão arquitetural.
- OpenSpec para Spec-Driven Development (SDD).

O framework da API, o framework web e as ferramentas de monorepo/build ainda não estão decididos. Não os assuma durante a implementação.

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
- Regras configuráveis por grupo; não codificar as regras do grupo piloto como universais.
- Integridade transacional acima de conveniência de interface.
- Dinheiro representado em centavos inteiros; nunca usar ponto flutuante.
- Histórico financeiro e de auditoria não deve ser apagado ou sobrescrito.
- Segurança por padrão e isolamento entre grupos.
- Decisões explícitas: não preencher lacunas de negócio com suposições.
