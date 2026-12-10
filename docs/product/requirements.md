# Requisitos iniciais

Este documento registra o escopo conhecido. Requisitos ainda sujeitos a decisão estão identificados como **Pendente**.

## Identidade e acesso

- Usuários possuem identidade global e podem participar de vários grupos.
- O perfil global contém dados pessoais básicos; preferências e configurações de participação pertencem à relação do usuário com cada grupo.
- Telefone é o identificador de contato e a forma de autenticação pretendida.
- Email é opcional no perfil inicial.
- Uma pessoa pode ter papéis diferentes em grupos diferentes.
- Permissões administrativas são atribuídas por grupo.

## Grupos

- Um usuário autorizado pode criar e administrar um grupo.
- Cada grupo mantém membros, regras, calendário, locais e configurações próprias.
- Um usuário pode pertencer a vários grupos.
- A associação de uma pessoa a um grupo deve ser única.

## Edições

- Uma edição representa uma ocorrência concreta do racha, com data, horário, local, capacidade e estado.
- Edições podem ser geradas a partir de uma agenda recorrente, mas cada ocorrência deve poder receber exceções.
- Uma edição pode ser cancelada, reagendada ou ter o local alterado.
- Alterações devem preservar histórico, autor, data e motivo.
- Status propostos: `DRAFT`, `OPEN`, `FULL`, `CLOSED`, `CANCELLED`, `COMPLETED`. A transição exata será especificada no domínio.

## Inscrições e vagas

- Uma inscrição é contextual a uma edição e a um membro do grupo.
- O papel de participação (jogador de linha ou goleiro) é definido por edição/inscrição, não como atributo global obrigatório do usuário.
- O sistema deve impedir mais inscrições confirmadas/reservadas do que a capacidade configurada por papel.
- A reserva temporária deve expirar automaticamente após o prazo configurado.
- O MVP permite validação manual de pagamento por administrador.
- Envio de comprovante não equivale à confirmação do pagamento.
- Deve existir fila de espera ordenada e promoção controlada quando surgir vaga.
- A promoção da fila deve ser segura sob concorrência.

## Pagamentos

- O MVP registra pagamento manual, comprovante e decisão do administrador.
- A plataforma deve distinguir valor devido, pagamento informado, pagamento validado e estorno/crédito.
- Integração Pix automática fica para fase posterior.
- Eventos de pagamento externos devem ser processados de forma idempotente.
- Valores devem ser armazenados sem perda de precisão.

## Caixa

- O grupo deve visualizar entradas, saídas e saldo.
- Pagamentos recebidos, pagamentos a goleiros, despesas, reembolsos e ajustes precisam ser rastreáveis.
- Lançamentos financeiros confirmados não devem ser editados ou apagados; correções devem ocorrer por lançamento compensatório.
- A política de crédito/reembolso em cancelamentos ainda está pendente.

## Notificações

- Participantes devem receber informação sobre confirmação, rejeição, expiração, promoção da fila, cancelamento, reagendamento e mudança de local.
- Canal e provedor de notificação do MVP ainda serão definidos.

## Requisitos não funcionais

- Isolamento rigoroso entre grupos.
- Autorização validada no backend e defesa em profundidade com RLS.
- Integridade transacional para alocação de vagas e lançamentos financeiros.
- Auditoria de operações administrativas e financeiras.
- Observabilidade de falhas, integrações e tarefas agendadas.
- Proteção de dados pessoais e comprovantes de pagamento.
- Testes automatizados de domínio, integração, autorização e concorrência.

## Fora do MVP inicial

- Liquidação Pix automática e conciliação bancária.
- Rateio automatizado avançado de despesas.
- Integrações com calendários externos.
- Chat interno ou substituição de aplicativos de mensagens.
- Formação automática de times por habilidade.
