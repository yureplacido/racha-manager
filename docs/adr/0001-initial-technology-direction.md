# ADR-0001 — Direção tecnológica inicial

- **Status:** Aceito como direção inicial; detalhes de implementação pendentes.
- **Data:** 2026-12-10

## Contexto

O Racha Manager precisa atender múltiplos grupos independentes, oferecer experiência web, aplicar regras transacionais de inscrição e pagamento e evoluir de conferência manual para integração financeira.

## Decisão

- TypeScript será utilizado no frontend e backend.
- Supabase será a plataforma gerenciada para PostgreSQL, autenticação, armazenamento e recursos complementares.
- O backend terá uma API de domínio dedicada para operações que exigem validação de regras, autorização, transações e integração com provedores.
- Frontend e backend serão aplicações com responsabilidades e ciclos de execução separados.
- OpenSpec será utilizado para organizar especificações e mudanças no fluxo SDD.

## Consequências

- O banco PostgreSQL será a autoridade para integridade e concorrência.
- RLS será usado como defesa em profundidade.
- Operações críticas não serão implementadas como simples atualizações client-side.
- Contratos compartilhados devem ser versionados e validados; a estratégia técnica será definida posteriormente.
- A escolha de framework, runtime, hospedagem, workspace e ferramentas de build permanece em aberto.

## Alternativas ainda não avaliadas

Frameworks específicos de frontend e backend, execução de workers e estratégia de deploy serão avaliados em ADRs próprios, considerando experiência de desenvolvimento, custos, operação, segurança e compatibilidade com Supabase.
