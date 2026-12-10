# Contribuindo

## Fluxo de trabalho

O projeto utiliza Spec-Driven Development com OpenSpec.

1. **Explore:** entenda o problema, o domínio e as restrições.
2. **Propose:** crie uma mudança OpenSpec para alterações funcionais ou arquiteturais relevantes.
3. **Review:** valide requisitos, critérios de aceite, riscos e decisões pendentes.
4. **Design:** registre impactos arquiteturais, contratos, dados, segurança e observabilidade.
5. **Tasks:** decomponha em tarefas pequenas e testáveis.
6. **Apply:** implemente conforme as tarefas aprovadas.
7. **Verify:** execute testes e confira aderência às specs.
8. **Archive:** sincronize as specs de referência e arquive a mudança.

## Quando criar uma mudança OpenSpec

Crie uma mudança para:
- novo comportamento de produto;
- alteração de regra de negócio;
- novo fluxo ou integração;
- mudança de modelo de dados ou API;
- alteração de autenticação, autorização ou RLS;
- mudança arquitetural relevante.

Correções triviais de documentação, typo e refatorações sem mudança observável podem seguir diretamente, desde que não contradigam specs.

## Convenções

- Documentação em português do Brasil.
- Código, identificadores, nomes de arquivos técnicos e contratos em inglês.
- Commits pequenos, objetivos e em inglês, preferencialmente no padrão Conventional Commits.
- Não misture refatoração ampla com mudança funcional sem necessidade.
- Não inclua dados reais de participantes, telefones, transações ou comprovantes.

## Pull requests

Uma PR deve informar:
- problema e motivação;
- mudança proposta;
- specs/OpenSpec relacionadas;
- evidências de testes;
- impacto em banco, API, segurança e operação;
- migrações e passos de rollout, quando aplicável.

Mudanças que afetem isolamento entre grupos exigem testes específicos de autorização e RLS.
