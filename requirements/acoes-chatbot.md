# Ações do chatbot (camada MCP + RAG) — PMS Kamra

Premissa: o chatbot usa a credencial mais restrita do Kamra para IA, uma conta de serviço com o escopo `guest.booking`. Ações fora desse escopo só usam rotas públicas do Kamra (sem credencial ou com o token de pré-check-in do hóspede) ou a base de conhecimento (RAG). As rotas de cada ação estão em `rotas-api-kamra.md`, com a mesma numeração.

1. Consultar disponibilidade de quartos para um período e número de hóspedes, com o preço total por plano de refeição e o valor devido agora.
2. Consultar disponibilidade aplicando um cupom de desconto.
3. Criar uma reserva para o hóspede (confirmada na hora ou pré-reserva aguardando pagamento, conforme a política do hotel).
4. Gerar o link de pagamento do adiantamento de uma reserva criada pelo chatbot.
5. Confirmar uma reserva criada pelo chatbot depois que o adiantamento foi pago (ou quando nada é devido agora).
6. Consultar o status de uma reserva criada pelo chatbot (situação, datas, total, valor pago, valor pendente, prazo da pré-reserva).
7. Consultar os dados do hotel (nome, endereço, telefone, e-mail, site, moeda, idioma, fuso horário, horários de check-in e check-out).
8. Consultar a moeda, a formatação de valores e a nomenclatura de impostos do hotel.
9. Listar os tipos de quarto, planos de refeição e experiências oferecidos pelo hotel.
10. Validar um cupom de desconto e explicar o desconto ao hóspede.
11. Listar os idiomas disponíveis nas páginas do hotel.
12. Consultar o resumo da estadia do hóspede a partir do link de pré-check-in (datas, quarto, horário de check-in, regras da casa, políticas de crianças, pets e cama extra).
13. Realizar o pré-check-in online do hóspede (documento, nacionalidade, endereço, horário previsto de chegada, pedidos especiais, consentimento e assinatura).
14. Enviar a foto do documento de identidade do hóspede durante o pré-check-in.
15. Informar ao hóspede as instruções de acesso ao quarto ou à propriedade.
16. Informar a tabela de preços da lavanderia durante a estadia.
17. Solicitar a coleta de roupas para a lavanderia durante a estadia.
18. Responder perguntas sobre o hotel a partir da base de conhecimento (serviços, comodidades, regras, localização, perguntas frequentes).
19. Explicar as políticas de pagamento e de cancelamento do hotel.
20. Encaminhar à equipe do hotel pedidos de alteração ou cancelamento de reserva.
