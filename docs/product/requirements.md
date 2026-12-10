# Requisitos do produto

Este documento consolida os requisitos aprovados para o MVP e distingue as configurações do grupo piloto das capacidades genéricas da plataforma.

## Identidade, acesso e grupos

- Usuários possuem identidade global e podem participar de vários grupos.
- Telefone é o identificador de contato; autenticação por telefone/OTP permanece sujeita à validação operacional.
- Email é opcional no perfil, mas pode ser informado para receber notificações.
- Cada grupo mantém membros, papéis administrativos, regras, calendário, locais, capacidade e configurações financeiras próprias.
- O papel de participação LINE ou GOALKEEPER é definido por inscrição/edição, não como atributo global do usuário.
- Cada grupo pode cadastrar vários locais e definir um local padrão. Novas edições recebem esse local por padrão; alterar o padrão não altera edições existentes.

## Agenda e edições

- Cada ocorrência é uma edição independente, com data, horário, local, capacidade, regras e estado próprios.
- O grupo configura regras recorrentes. O sistema gera automaticamente as edições dos próximos 30 dias e mantém essa janela atualizada.
- O administrador pode alterar ou cancelar uma ocorrência sem alterar a regra recorrente nem outras edições.
- O grupo piloto joga às segundas e sextas; esses dias são configuração do piloto, não regra universal.
- Reagendamento preserva automaticamente as inscrições existentes. Não exige reconfirmação; quem não puder comparecer pode cancelar conforme a política do grupo.
- Mudança de local preserva inscrições e pagamentos e gera notificação.
- Cancelamento da edição encerra inscrições e promoções da fila, preservando todos os registros.

## Inscrições, vagas e fila

- Capacidade é configurável separadamente por papel de participação.
- O grupo piloto começa com 10 vagas LINE e até 4 vagas GOALKEEPER.
- A inscrição LINE reserva uma vaga por 30 minutos, prazo configurável por grupo.
- O envio do comprovante dentro do prazo mantém a vaga reservada durante a análise administrativa.
- O timestamp oficial de envio é gerado pelo backend e define a prioridade temporal entre comprovantes pendentes.
- O envio de comprovante não confirma pagamento.
- Comprovante rejeitado permite novo envio em até 30 minutos. São permitidos no máximo 3 envios no total por inscrição. Cada rejeição abre o prazo de correção; após a terceira rejeição ou expiração do prazo, a inscrição é encerrada e a vaga liberada.
- Quando uma vaga LINE é liberada, o primeiro participante elegível da fila é promovido automaticamente e recebe 30 minutos para pagar e enviar comprovante.
- Filas LINE e GOALKEEPER são independentes e ordenadas cronologicamente.
- Inscrição GOALKEEPER é confirmada automaticamente se houver capacidade disponível; não exige pagamento.
- A promoção de fila e a reserva de vagas devem ser atômicas e seguras sob concorrência.

## Pagamentos e caixa

- MVP utiliza Pix estático configurado por grupo: chave Pix, titular e instruções; QR Code estático é opcional.
- O participante realiza o Pix fora da plataforma e envia comprovante PDF ou imagem.
- Um administrador autorizado aprova ou rejeita o comprovante, com justificativa para rejeição.
- O sistema separa comprovante, revisão, confirmação de pagamento e lançamento financeiro.
- A confirmação manual e a futura confirmação automática devem utilizar o mesmo caso de uso de domínio para confirmar pagamento.
- A arquitetura deve permitir substituir o provedor manual por um provedor Pix dinâmico via configuração/adaptador, sem reescrever inscrição, financeiro ou notificações.
- O caixa mantém ledger auditável e imutável. Correções são lançamentos compensatórios.
- Pagamentos a goleiros e despesas são registrados como saídas do caixa.
- O sistema não cobra taxa do participante no MVP. Monetização/recuperação dos custos da plataforma fica para decisão futura e não deve ser misturada ao caixa esportivo do grupo.

## Check-in e presença

- Check-in é obrigatório para LINE e GOALKEEPER.
- Para LINE, check-in só é permitido após pagamento confirmado.
- Para GOALKEEPER, check-in depende da inscrição confirmada, sem condição de pagamento.
- Janela padrão do piloto abre 2 horas antes do início da edição e fecha no horário de início; cada grupo pode configurar a janela.
- O grupo configura o tratamento de ausência por falta de check-in, incluindo registro automático de ausência e liberação ou não da vaga.
- Check-ins manuais por administrador devem ser auditados.

## Cancelamentos e créditos

- Cancelamento de edição com pagamento confirmado: cada participante escolhe entre reembolso e crédito dentro de prazo configurável. Se não escolher até o prazo, o valor vira crédito automaticamente.
- Cancelamento individual: política configurável por grupo. Padrão do piloto: permitido até 12 horas antes; vaga liberada imediatamente; crédito integral se outro participante ocupar a vaga; sem crédito automático se a vaga não for preenchida. Exceções administrativas exigem justificativa e auditoria.
- Reagendamento mantém inscrições; participantes indisponíveis podem cancelar conforme a política individual.
- Créditos, reembolsos e pagamentos devem ser rastreáveis sem apagar lançamentos originais.

## Notificações

- MVP oferece notificações internas e por email.
- Eventos essenciais incluem inscrição, comprovante enviado, aprovação/rejeição, expiração, promoção da fila, check-in, mudança de local, reagendamento e cancelamento.
- Entrega externa deve ser assíncrona, resiliente e apoiada por outbox.
- WhatsApp fica fora do MVP.

## Requisitos não funcionais

- Isolamento rigoroso entre tenants, autorização no backend e RLS.
- Integridade transacional para vagas, pagamentos e ledger.
- Idempotência para tarefas agendadas, comandos repetidos e webhooks futuros.
- Auditoria de operações administrativas e financeiras.
- Comprovantes em bucket privado, com validação de arquivo e URLs assinadas.
- Valores monetários em centavos inteiros ou decimal exato, nunca float.
- Testes de domínio, integração, autorização, isolamento e concorrência.

## Configuração inicial do grupo piloto

- Dias: segunda e sexta.
- Capacidade: 10 LINE e até 4 GOALKEEPER por edição.
- LINE com colete próprio: R$ 12,00.
- LINE sem colete próprio: R$ 13,00.
- Goleiro recebe R$ 20,00 por edição, pagos com recursos do caixa.
- Reserva LINE: 30 minutos.
- Check-in: abre 2 horas antes e fecha no início.
- Geração de edições: janela móvel de 30 dias.
- Cancelamento individual: até 12 horas antes.

Esses valores são configuração do piloto e não defaults universais do SaaS.
