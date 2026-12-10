# Segurança e isolamento multi-tenant

## Modelo de confiança

O Racha Manager é multi-tenant. O isolamento entre grupos é requisito de segurança de primeira classe, não apenas filtro de interface.

## Autenticação

- Supabase Auth é a solução de autenticação prevista.
- Login por telefone/OTP é a intenção inicial; disponibilidade, custos, limites e UX devem ser validados antes da decisão final.
- Email pode ser opcional no perfil.
- Identificadores internos devem ser UUIDs, sem usar telefone como chave primária.
- Alterações de telefone precisam de fluxo de verificação e proteção contra tomada de conta.

## Autorização

- Papéis são atribuídos no escopo do grupo.
- Toda operação administrativa deve verificar membership, status e permissão no servidor.
- O backend deve negar por padrão.
- Não confiar em IDs enviados pelo cliente para inferir acesso.
- Acesso de suporte da plataforma deve ser excepcional, limitado e auditado.

## Row Level Security

- Habilitar RLS nas tabelas expostas por APIs do Supabase.
- Criar políticas com base em membership válida e papel no grupo.
- Testar explicitamente tentativas de leitura e escrita cruzando tenants.
- Usar chaves estrangeiras e constraints para impedir relacionamentos entre entidades de grupos diferentes.
- A chave `service_role` nunca pode estar no frontend.
- Operações privilegiadas devem ser restritas ao backend e protegidas por autorização explícita.

## Storage

- Comprovantes e documentos devem ficar em buckets privados.
- Upload deve validar tamanho, tipo, extensão e conteúdo sempre que possível.
- Downloads devem usar autorização e URLs assinadas com validade curta.
- Não armazenar comprovantes públicos nem expor paths previsíveis.
- Definir política de retenção e exclusão compatível com obrigações legais.

## Dados pessoais

- Coletar somente o necessário.
- Proteger telefone, email e comprovantes.
- Definir finalidade, retenção, exportação e exclusão de dados.
- Considerar LGPD desde o desenho.
- Evitar dados reais em fixtures, logs, testes e ambientes não produtivos.

## Auditoria e operação

- Registrar ator, ação, recurso, timestamp e resultado para operações sensíveis.
- Nunca registrar tokens, segredos, OTPs ou conteúdo integral de comprovantes em logs.
- Monitorar tentativas de acesso negado, falhas de autorização e eventos anômalos.
- Rotacionar segredos e separar credenciais por ambiente.

## Testes mínimos de segurança

- Participante do grupo A não lê nem altera recursos do grupo B.
- Membro removido perde acesso conforme política definida.
- Participante não executa ações administrativas.
- Usuário não acessa comprovante de outro participante sem permissão.
- Alterar IDs no payload não permite IDOR.
- Webhooks rejeitam assinaturas inválidas e eventos duplicados não duplicam lançamentos.
