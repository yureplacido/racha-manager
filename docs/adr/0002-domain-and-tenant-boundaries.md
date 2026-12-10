# ADR-0002 — Limites de domínio e tenant

- **Status:** Aceito como princípio de domínio.
- **Data:** 2026-12-10

## Contexto

O produto atende vários grupos. Uma pessoa pode participar de vários grupos e exercer papéis diferentes em cada um. Sua função em uma edição também pode variar.

## Decisão

- `RachaGroup` é a raiz de tenant.
- `RachaMembership` representa a associação de uma pessoa a um grupo.
- Papéis administrativos são atribuídos no escopo do grupo.
- Preferências como possuir colete pertencem à configuração do membro naquele grupo.
- Papel de participação (`LINE` ou `GOALKEEPER`) pertence à inscrição/edição, não ao perfil global.
- Edições concretas pertencem a um grupo e têm capacidade e regras próprias.

## Consequências

- Consultas e comandos devem ser autorizados no escopo do tenant.
- Relacionamentos entre entidades de grupos diferentes devem ser impossíveis por constraints, não apenas evitados pela aplicação.
- A modelagem física deverá considerar chaves estrangeiras compostas, índices e RLS.
- Não se deve codificar a configuração do grupo piloto como regra universal.
