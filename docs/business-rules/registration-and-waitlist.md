# Regras de negócio — inscrições, comprovantes e fila

## Categorias e capacidade

- Cada edição configura capacidade independente para LINE e GOALKEEPER.
- Configuração inicial do piloto: 10 LINE e até 4 GOALKEEPER.
- Papel é definido por inscrição/edição, nunca como atributo global obrigatório.
- Capacidades e limites são configuráveis por grupo/edição.

## Inscrição LINE e reserva

1. Participante solicita inscrição em uma edição aberta.
2. Backend valida elegibilidade, capacidade, duplicidade e janela de inscrição.
3. Havendo vaga, cria reserva temporária de 30 minutos (configurável) e pagamento PENDING.
4. Sistema apresenta a chave Pix estática e os dados configurados pelo grupo.
5. Participante realiza o Pix fora da plataforma e envia PDF ou imagem do comprovante.
6. Envio dentro dos 30 minutos altera pagamento para UNDER_REVIEW e inscrição para PAYMENT_UNDER_REVIEW.
7. A vaga permanece reservada enquanto a análise administrativa estiver pendente.
8. Se nenhum comprovante for enviado no prazo inicial, reserva e inscrição expiram e a vaga pode ser promovida para a fila.

O timestamp oficial do primeiro envio é gerado pelo backend/banco. Não aceitar timestamp fornecido pelo navegador ou aplicativo.

## Revisão de comprovante

- Envio de comprovante é evidência, não confirmação de liquidação.
- Cada comprovante é armazenado como uma tentativa imutável, sem sobrescrever arquivos anteriores.
- O administrador aprova ou rejeita com ator e timestamp.
- Rejeição exige motivo e abre prazo de 30 minutos para novo envio.
- São permitidos no máximo 3 envios totais por inscrição: envio inicial + até 2 correções.
- Cada rejeição antes do limite abre uma nova janela de 30 minutos.
- Se o terceiro comprovante for rejeitado, ou se o prazo de correção expirar, a inscrição é encerrada e a vaga liberada.
- Se aprovado, pagamento passa para PAID e inscrição para CONFIRMED.
- A ordem de prioridade entre comprovantes sob análise é definida pelo primeiro proof_submitted_at válido, não pela ordem de aprovação.
- Uma aprovação tardia não deve prejudicar participante que enviou comprovante no prazo. O sistema deve manter a reserva até a decisão administrativa.
- Uma aprovação/rejeição repetida deve ser idempotente; decisões concorrentes devem ser impedidas por controle transacional.

## Goleiros

- Inscrição GOALKEEPER é confirmada automaticamente se houver vaga.
- Goleiro não paga pela inscrição.
- Capacidade de goleiros é independente e configurável; piloto inicia com 4.
- Goleiros também precisam realizar check-in obrigatório.
- Goleiro pode ser promovido automaticamente da fila própria, sem etapa de pagamento.

## Fila de espera

- Filas LINE e GOALKEEPER são independentes e FIFO por created_at/sequence gerado no servidor, com desempate determinístico.
- Quando vaga LINE é liberada, sistema promove automaticamente o primeiro elegível e inicia reserva de 30 minutos para pagamento/comprovante.
- Quando vaga GOALKEEPER é liberada, sistema promove e confirma automaticamente o primeiro elegível.
- Participante promovido recebe notificação interna e email.
- Se reserva LINE expirar ou não houver comprovante, a vaga é oferecida ao próximo.
- Promoção, reserva e consumo da vaga devem ocorrer em transação/lock que impeça dupla alocação.
- Administrador pode intervir somente com permissão e trilha de auditoria; intervenção não deve apagar a ordem original.

## Check-in e ausência

- Check-in é obrigatório para ambas as categorias.
- LINE só pode fazer check-in com pagamento PAID e inscrição CONFIRMED.
- GOALKEEPER pode fazer check-in com inscrição CONFIRMED, sem pagamento.
- Janela padrão do piloto: abre 2 horas antes do início e fecha no início. O grupo pode configurar a janela.
- Grupo configura o que ocorre com quem não fizer check-in: registrar ausência automaticamente e liberar ou não a vaga.
- Check-in manual por administrador exige ator e auditoria.

## Cancelamento individual

Política padrão do piloto:
- Participante pode cancelar até 12 horas antes do início.
- Vaga é liberada imediatamente e a fila é processada.
- Se outro participante ocupar a vaga, o cancelado recebe crédito integral.
- Se ninguém ocupar a vaga, não há crédito automático.
- Administrador pode conceder exceção com justificativa e auditoria.

A política é configurável por grupo. Cancelamento não apaga pagamento nem lançamento financeiro original.

## Configuração do grupo piloto

- Segunda e sexta.
- 10 vagas LINE e 4 GOALKEEPER.
- LINE com colete: R$ 12,00; sem colete: R$ 13,00.
- Goleiro recebe R$ 20,00 por edição, pago pelo caixa.
