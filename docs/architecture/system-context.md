# Contexto do sistema

## Objetivo

Descrever os limites externos do Racha Manager e as responsabilidades de alto nível, sem antecipar frameworks ainda não escolhidos.

## Atores

- **Participante:** consulta edições, mantém perfil, inscreve-se, envia comprovante e acompanha status.
- **Administrador do grupo:** configura o grupo, agenda, edições, membros, inscrições, pagamentos e caixa.
- **Responsável financeiro:** executa tarefas financeiras conforme permissão.
- **Operador da plataforma:** suporte operacional com acesso restrito, auditado e excepcional.

## Sistemas externos

- **Supabase Auth:** autenticação e identidade.
- **Supabase PostgreSQL:** persistência transacional.
- **Supabase Storage:** armazenamento privado de comprovantes e arquivos.
- **Supabase Realtime:** atualização de telas quando útil; não é fonte de verdade para comandos.
- **Provedor Pix (futuro):** criação de cobranças e notificação de pagamentos.
- **Provedor de mensagens (a definir):** notificações transacionais, se adotado.

## Containers lógicos

1. **Web App:** experiência de participantes e administradores.
2. **Domain API:** autenticação/autorização de comandos, regras de domínio, transações e integrações.
3. **Supabase:** identidade, banco, storage e recursos gerenciados.
4. **Background Workers:** expiração de reservas, promoção da fila, notificações e webhooks. A forma de execução será decidida junto à plataforma de backend.

## Fluxos de confiança

- O frontend não é confiável para determinar disponibilidade, preço, autorização ou estado financeiro.
- Comandos de domínio devem ser validados no backend.
- O backend acessa o banco com credenciais e permissões apropriadas; credenciais privilegiadas nunca são expostas ao navegador.
- RLS complementa, mas não substitui, autorização explícita no backend.
- Integrações externas são tratadas como sistemas não confiáveis: validar assinatura/autenticidade, idempotência e payloads.

## Diagrama de contexto (C4 simplificado)

```mermaid
flowchart LR
  P[Participante] --> WEB[Web App]
  A[Administrador] --> WEB
  WEB --> API[Domain API]
  API --> AUTH[Supabase Auth]
  API --> DB[(Supabase PostgreSQL)]
  API --> ST[Supabase Storage]
  WEB -. atualizações .-> RT[Supabase Realtime]
  API -. futuro .-> PIX[Provedor Pix]
  API -. futuro .-> MSG[Provedor de mensagens]
  API --> WORK[Background Workers]
  WORK --> DB
```

## Decisões em aberto

- Framework e runtime da API.
- Framework do frontend.
- Organização física dos projetos e estratégia de compartilhamento de contratos.
- Execução de tarefas agendadas e workers.
- Provedor/canal de notificações.
- Estratégia de ambientes e deploy.
