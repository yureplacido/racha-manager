# Regras de negócio — ciclo de vida das edições

## Edição concreta

Uma edição representa uma ocorrência específica. A agenda recorrente gera ocorrências, mas não substitui o registro individual de cada edição.

Cada edição deve registrar data, horário, local, capacidade, estado e snapshot das condições relevantes para inscrições e pagamentos.

## Estados candidatos

- `DRAFT`: ainda não publicada.
- `OPEN`: inscrições abertas.
- `FULL`: capacidades preenchidas; fila pode continuar aberta conforme configuração.
- `CLOSED`: inscrições encerradas pelo administrador ou por regra.
- `CANCELLED`: edição cancelada.
- `COMPLETED`: edição concluída.

Reagendamento não precisa ser um estado operacional permanente separado. Deve ser registrado como evento de alteração, mantendo o estado atual coerente.

## Mudança de local

- Pode ocorrer sem alterar data e horário.
- Deve registrar local anterior, novo local, ator, motivo e timestamp.
- Participantes devem ser notificados.
- A decisão de exigir reconfirmação após mudança de local está pendente.
- Inscrições e pagamentos devem ser preservados, salvo decisão explícita em contrário.

## Reagendamento

- Deve preservar histórico da data/horário anterior e novo.
- Deve registrar motivo, ator e momento da alteração.
- Deve notificar participantes e responsáveis.
- Reagendamento não reinicia automaticamente prazos de pagamento já iniciados.
- A política de reconfirmação dos participantes está pendente.
- Participante que não puder comparecer na nova data deve poder liberar sua vaga, conforme política aprovada.

## Cancelamento

- Encerra novas inscrições e impede promoção da fila.
- Inscrições e pagamentos não devem ser apagados.
- Deve registrar motivo, ator e timestamp.
- Política de crédito/reembolso para pagamentos já realizados está pendente.
- O encerramento financeiro deve ser rastreável.

## Locais

A necessidade indicada é suportar o local habitual do grupo e ocasiões em que outro espaço é alugado. A decisão recomendada é permitir múltiplos locais cadastrados por grupo e também um local avulso em uma edição, mas isso precisa ser confirmado.

## Agenda e disponibilidade

- Regras recorrentes iniciais do grupo piloto: segunda e sexta.
- Deve ser possível criar exceções por feriados, indisponibilidade do local, horário especial e cancelamento.
- Um calendário de disponibilidade do local pode ser considerado, sem integração externa no MVP.
