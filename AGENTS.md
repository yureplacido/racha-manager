# Instruções para agentes de desenvolvimento

## Antes de agir

1. Leia `README.md`, este arquivo e os documentos relevantes em `docs/`.
2. Consulte `openspec/config.yaml`, as specs relacionadas e mudanças ativas em `openspec/changes/`.
3. Identifique requisitos conflitantes, lacunas e decisões pendentes antes de propor implementação.
4. Não trate exemplos do grupo piloto como regras universais do produto.

## Spec-Driven Development

- Toda mudança funcional ou arquitetural relevante deve começar por uma proposta OpenSpec.
- Não implemente uma mudança apenas com base em conversa informal quando ela altera comportamento, contrato, persistência, segurança ou operação.
- A proposta deve descrever motivação, escopo, comportamento esperado, critérios de aceite, impactos e riscos.
- O desenho deve considerar modelo de domínio, persistência, autorização, concorrência, observabilidade e testes.
- Tarefas devem ser pequenas, verificáveis e ordenadas por dependência.
- Não marque tarefas concluídas sem evidência de implementação e teste.
- Ao concluir, sincronize as specs de referência e arquive a mudança conforme o fluxo OpenSpec.

## Regras de negócio

- Se uma regra não estiver documentada ou estiver marcada como pendente, pergunte ao responsável pelo produto. Não invente um default silencioso.
- Valores, prazos, capacidade, papéis, métodos de pagamento e políticas devem ser configuráveis por grupo quando fizer sentido.
- Papel de goleiro ou jogador de linha é contextual à edição/inscrição; não é uma característica global imutável da pessoa.
- A confirmação manual de pagamento é diferente da liquidação financeira.
- Comprovante enviado não significa pagamento confirmado.
- Nunca permita overbooking: operações de reserva, confirmação e promoção da fila precisam ser seguras sob concorrência.
- Reagendamento, cancelamento e mudança de local devem preservar histórico e trilha de auditoria.

## Engenharia

- TypeScript com tipagem estrita; evite `any` e conversões não justificadas.
- Separe domínio, aplicação, infraestrutura e apresentação conforme a complexidade real, sem criar abstrações sem necessidade.
- Mantenha frontend e backend como aplicações com responsabilidades e ciclos de execução independentes.
- Não acesse tabelas diretamente pelo frontend para contornar regras de domínio. Use API para comandos transacionais.
- Nunca exponha credenciais privilegiadas do Supabase no cliente.
- Aplique autorização no servidor e políticas RLS no banco como defesa em profundidade.
- Dinheiro deve ser armazenado em centavos inteiros ou tipo decimal exato; nunca `float`/`double`.
- Operações externas devem considerar idempotência, timeout, retry e observabilidade.
- Não adicione dependências sem justificar manutenção, segurança e benefício.

## Qualidade

- Inclua testes unitários para regras de domínio.
- Inclua testes de integração para persistência, transações, autorização e concorrência.
- Inclua testes de isolamento multi-tenant.
- Atualize documentação, exemplos e diagramas quando contratos ou decisões mudarem.
- Não afirme que testes foram executados se não foram.
- Não faça commit de segredos, dados pessoais reais ou comprovantes de pagamento.

## Comunicação

- Responda em português do Brasil.
- Use inglês para identificadores, nomes de tipos, APIs, pastas e código.
- Explicite suposições, riscos e decisões pendentes.
- Prefira mudanças pequenas e revisáveis.
