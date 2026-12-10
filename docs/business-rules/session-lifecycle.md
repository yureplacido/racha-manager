# Regras de negócio — ciclo de vida das edições

## Edição concreta e recorrência

- Cada edição representa uma ocorrência independente, com data, horário, local, capacidades e snapshot das regras financeiras/operacionais.
- Grupo configura dias, horários e recorrência.
- Sistema gera automaticamente as ocorrências dos próximos 30 dias e mantém a janela móvel atualizada por rotina idempotente.
- Grupo piloto configura segunda e sexta.
- Administrador pode editar ou cancelar uma ocorrência sem alterar a regra recorrente ou outras edições.
- Exceções incluem feriados, indisponibilidade do local, horário especial e cancelamento.

## Locais

- Grupo pode cadastrar múltiplos locais.
- Um local pode ser definido como padrão.
- Novas edições recebem automaticamente o local padrão.
- Administrador pode selecionar outro local já cadastrado.
- Alterar o local padrão não altera edições existentes.
- No MVP, edição seleciona um local cadastrado; local avulso não faz parte da decisão aprovada.
- Mudança de local em edição existente preserva inscrições e pagamentos e gera notificação.

## Estados candidatos

- DRAFT: ainda não publicada.
- OPEN: inscrições abertas.
- FULL: capacidade ocupada; fila pode continuar ativa.
- CLOSED: inscrições encerradas.
- CANCELLED: edição cancelada.
- COMPLETED: edição concluída.

Reagendamento é evento auditável, não precisa ser estado operacional permanente.

## Reagendamento

- Registrar data/horário anterior e novo, motivo, ator e timestamp.
- Preservar automaticamente todas as inscrições e pagamentos.
- Não exigir reconfirmação dos participantes.
- Participante que não puder comparecer à nova data pode cancelar conforme política individual do grupo.
- Notificar todos os participantes.
- Reagendamento não reinicia prazo de pagamento/reserva já iniciado.

## Check-in e ausência

- Check-in obrigatório para LINE e GOALKEEPER.
- LINE precisa ter pagamento confirmado; GOALKEEPER precisa apenas de inscrição confirmada.
- Janela padrão do piloto abre 2 horas antes e fecha no horário de início.
- Janela e política de ausência são configuráveis por grupo.
- Grupo define se ausência sem check-in será registrada automaticamente e se a vaga será liberada.
- Check-in administrativo tardio pode ser permitido por exceção, sempre com auditoria.

## Cancelamento da edição

- Impede novas inscrições e promoções da fila.
- Preserva inscrições, pagamentos e histórico.
- Notifica participantes.
- Participantes com pagamento confirmado escolhem crédito ou reembolso dentro de prazo configurável.
- Ausência de escolha até o prazo converte o valor em crédito automaticamente.
- O prazo e a operação de conversão devem ser idempotentes.
- Reembolso pode exigir processamento externo/manual no MVP e registro do resultado.

## Cancelamento individual

Política padrão do grupo piloto:
- Permitido até 12 horas antes do início.
- Vaga liberada imediatamente.
- Se outro participante ocupar a vaga, o participante que cancelou recebe crédito integral.
- Se a vaga não for preenchida, não há crédito automático.
- Exceções administrativas exigem motivo, ator e auditoria.

## Auditoria e notificações

Toda alteração de data, horário, local, estado, capacidade ou política deve registrar ator, timestamp, motivo e valores anteriores/novos quando aplicável. Participantes afetados recebem notificação interna e email.
