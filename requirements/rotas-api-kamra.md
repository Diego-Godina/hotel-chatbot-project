# Rotas da API do Kamra para cada ação do chatbot

Este documento liga cada ação de `acoes-chatbot.md` (mesma numeração) à rota do Kamra que a executa. As rotas foram levantadas no código-fonte do Kamra (`kamra/guest_booking.py`, `kamra/public_api.py`, `kamra/apps.py`, `kamra/api.py`, `kamra/languages.py`, `kamra/mcp_tools.py`, `kamra/service_accounts.py`, `kamra/mcp_http.py`), não testadas em execução. Confirme os parâmetros na referência da API do Kamra antes de implementar.

## Formas de acesso

| Tipo de acesso | Como chamar | Credencial |
| --- | --- | --- |
| Conta de serviço `guest.booking` via REST | `GET` ou `POST https://<site>/api/method/kamra.<módulo>.<função>` | Cabeçalho `Authorization: token <api_key>:<api_secret>` |
| Conta de serviço `guest.booking` via MCP | `POST https://<site>/mcp` (JSON-RPC, `tools/call` com o nome da ferramenta) | Mesmo cabeçalho `Authorization: token ...` + `X-Kamra-Property: <property>` quando o usuário da chave não está limitado a um único hotel |
| Rota pública | `GET` ou `POST https://<site>/api/method/kamra.<módulo>.<função>` | Nenhuma. Não envie a chave de serviço: fora do escopo `guest.booking` a chamada é recusada |
| Rota pública com token de pré-check-in | Igual à rota pública, com o parâmetro `token` | Token do link de pré-check-in que o hotel envia ao hóspede (o chatbot precisa recebê-lo do hóspede) |
| Base de conhecimento (RAG) | Sem chamada ao Kamra no momento da conversa | Documentos do hotel indexados; podem ser alimentados pela rota `showcase` |

O escopo `guest.booking` libera apenas as ferramentas `guest_search_stay`, `guest_hold_booking`, `guest_payment_link`, `guest_confirm_booking` e `guest_booking_status` e as rotas REST `apps.property_profile` e `api.property_locale`. A chave só enxerga as reservas que ela mesma criou. A conta é criada por um administrador de TI em `kamra.service_accounts.create_service_account(account_name, scopes="guest.booking", properties)` ou pela tela de contas de serviço.

Limites por chave e por hora (`guest_booking.py`): busca 120, criação de reserva 20, link de pagamento 30, leituras 240. As rotas públicas têm limite por IP; como todas as chamadas do chatbot saem do mesmo servidor, prefira as rotas da conta de serviço sempre que houver equivalente.

## Rotas por ação

### 1. Consultar disponibilidade

- **MCP:** `guest_search_stay`
- **REST:** `GET /api/method/kamra.guest_booking.search` (conta de serviço)
- **Parâmetros:** `property` (no REST; no MCP vem do cabeçalho), `check_in_date`, `check_out_date` (obrigatórios); `adults` (padrão 2), `children`, `child_ages` (lista de idades), `voucher_code`
- **Retorno:** por tipo de quarto, `available`, `reason` quando não cabe, `needs_confirmation`, `rooms_left`, `quote`/`plans` (total por plano de refeição) e o valor devido agora pela política de pagamento

### 2. Consultar disponibilidade com cupom

- Mesma rota da ação 1, com `voucher_code` preenchido. Cada plano passa a trazer o valor com desconto e o valor original (`list_amount`). Um cupom inválido é ignorado aqui; use a ação 10 para explicar o motivo.

### 3. Criar reserva

- **MCP:** `guest_hold_booking`
- **REST:** `POST /api/method/kamra.guest_booking.hold` (conta de serviço)
- **Parâmetros obrigatórios:** `property`, `room_type`, `check_in_date`, `check_out_date`, `guest_name`, `phone`
- **Parâmetros opcionais:** `email`, `adults`, `children`, `child_ages`, `meal_plan`, `special_requests`, `voucher_code`, `idempotency_key` (use sempre, para que uma nova tentativa não duplique a reserva)
- **Retorno:** `reservation` (código da reserva), `status`, `confirmed`, datas, `amount_after_tax`, `advance_due`, `advance_paid`, `still_due_now`, `payment_policy`, `hold_expires_on`, `needs_confirmation`, `confirmation_reason`
- **Comportamento:** sem valor devido agora, a reserva é confirmada na hora. Com adiantamento devido, fica `Pending Payment` até `hold_expires_on` e é liberada se não for paga. Se o hotel usa "pedido de reserva" ou o grupo excede a capacidade padrão do quarto, fica `Requested` até a equipe aprovar.
- **Observação para a camada:** o retorno não traz nome, telefone nem e-mail do hóspede. Guarde no chatbot a associação entre `reservation` e o contato informado, para verificar a identidade nas ações 4 a 6.

### 4. Gerar link de pagamento do adiantamento

- **MCP:** `guest_payment_link`
- **REST:** `POST /api/method/kamra.guest_booking.payment_link` (conta de serviço)
- **Parâmetro:** `reservation`
- **Retorno:** os campos de status da reserva + `url`, `amount`, `currency`
- **Recusas:** reserva não criada por esta chave; reserva fora de `Pending Payment`, `Held` ou `Confirmed`; nada devido agora. O pagamento confirmado pelo gateway confirma a reserva automaticamente.

### 5. Confirmar reserva após o pagamento

- **MCP:** `guest_confirm_booking`
- **REST:** `POST /api/method/kamra.guest_booking.confirm` (conta de serviço)
- **Parâmetro:** `reservation`
- **Retorno:** os campos de status da reserva
- **Recusas:** adiantamento ainda não pago; reserva fora de `Pending Payment` ou `Held`. O Kamra só confirma quando a política do hotel é cumprida, nunca por decisão do modelo.

### 6. Consultar status da reserva

- **MCP:** `guest_booking_status`
- **REST:** `GET /api/method/kamra.guest_booking.status` (conta de serviço)
- **Parâmetro:** `reservation`
- **Retorno:** `reservation`, `status`, `confirmed`, `room_type`, `check_in_date`, `check_out_date`, `amount_after_tax`, `advance_due`, `advance_paid`, `still_due_now`, `payment_policy`, `hold_expires_on`
- **Limite:** só reservas criadas por esta chave. Reservas feitas por outros canais (site, OTA, recepção) não aparecem.

### 7. Consultar dados do hotel

- **REST:** `GET /api/method/kamra.apps.property_profile` (conta de serviço)
- **Parâmetro:** `property`
- **Retorno:** `name`, `legal_name`, `logo_url`, `address` (rua, cidade, estado, país, CEP), `phone`, `email`, `website`, `tax_id`, `currency`, `locale`, `language`, `timezone`, horários de check-in e check-out

### 8. Consultar moeda, formatação e impostos

- **REST:** `GET /api/method/kamra.api.property_locale` (conta de serviço)
- **Parâmetro:** `property`
- **Retorno:** moeda, locale numérico, vocabulário de impostos do país e integrações ativas (gateways, documentos)

### 9. Listar tipos de quarto, planos de refeição e experiências

- **REST:** `GET /api/method/kamra.public_api.showcase` (pública)
- **Parâmetros:** `property`; opcionais `listing_slug`, `location_slug`
- **Retorno:** `property` (descrição, comodidades, galeria, endereço, coordenadas, regras da casa, políticas de crianças, pets e cama extra, horários, perguntas frequentes, prazo de cancelamento grátis, multa de cancelamento, percentual de adiantamento, forma de pagamento, mínimo de noites), `room_types` (nome, descrição, capacidade, tipo de cama, vista, comodidades, preço base, fotos), `meal_plans` (código, nome, preço por adulto), `experiences` (nome, categoria, preço, duração, descrição)
- **Uso no RAG:** esta rota é a melhor fonte para indexar o conteúdo do hotel (ações 18 e 19).
- Para descobrir o `property` do site, use `GET /api/method/kamra.public_api.default_property` (pública).

### 10. Validar cupom de desconto

- **REST:** `GET /api/method/kamra.public_api.check_voucher` (pública)
- **Parâmetros:** `property`, `code`; opcional `nights` (padrão 1)
- **Retorno:** `ok`, `message` (texto pronto para o hóspede), `discount_type`, `value`. Nunca lança erro.

### 11. Listar idiomas disponíveis

- **REST:** `GET /api/method/kamra.languages.enabled_ui_languages` (pública)
- **Parâmetros:** nenhum
- **Retorno:** `enabled` (códigos de idioma; inglês sempre incluído)

### 12. Consultar resumo da estadia pelo link de pré-check-in

- **REST:** `GET /api/method/kamra.public_api.precheckin_info` (pública com token)
- **Parâmetro:** `token`
- **Retorno:** dados do hóspede (`full_name`, `email`, `phone`, `nationality`, documento), da estadia (`reservation`, `check_in_date`, `check_out_date`, `nights`, `room_type`, `checkin_time`, ocupantes) e políticas (`house_rules`, `children_policy`, `pets_policy`, `extra_bed_policy`), além de `status` e `locked`

### 13. Realizar pré-check-in online

- **REST:** `POST /api/method/kamra.public_api.precheckin_submit` (pública com token; limite de 20 por hora)
- **Parâmetros obrigatórios:** `token`, `id_type`, `id_number`
- **Parâmetros opcionais:** `email`, `nationality`, `address_line`, `city`, `eta` (horário previsto de chegada), `special_requests`, `signature`, `consent`, `id_image`, `address_image`, `occupants`
- **Retorno:** `ok`, `precheckin_status` e os dados gravados

### 14. Enviar foto do documento

- **REST:** `POST /api/method/kamra.public_api.precheckin_upload_id` (pública com token; limite de 10 por hora)
- **Parâmetros:** `token`, `data` (imagem)
- **Retorno:** `ok`. O arquivo é guardado como privado. É opcional: o pré-check-in funciona sem ele.

### 15. Informar instruções de acesso

- **REST:** `GET /api/method/kamra.public_api.access_info` (pública com token)
- **Parâmetro:** `token`
- **Retorno:** `released`, `access_instructions` e `gates`. As instruções só são liberadas quando a reserva está `Confirmed` ou `Checked In`, o depósito está quitado, o pré-check-in foi enviado (se o hotel exigir) e a equipe liberou o acesso; caso contrário, `released` vem 0 com a mensagem de que ainda não estão disponíveis.

### 16. Informar preços da lavanderia

- **REST:** `GET /api/method/kamra.public_api.laundry_info` (pública com token)
- **Parâmetro:** `token`
- **Retorno:** `rates` (tabela de preços), `guest_name`, `room_no`, `has_open_order`, `status`

### 17. Solicitar coleta de lavanderia

- **REST:** `POST /api/method/kamra.public_api.request_guest_laundry` (pública com token; limite de 10 por hora)
- **Parâmetros:** `token`; opcionais `notes`, `express` (0 ou 1)
- **Retorno:** `ok`, `order`, `status` (`Requested`), `already` quando já existe um pedido aberto. A equipe conta e precifica as peças na coleta.

### 18. Responder perguntas sobre o hotel

- **Sem rota em tempo de conversa:** resposta pela base de conhecimento (RAG).
- **Fontes no Kamra para alimentar o RAG:** `public_api.showcase` (ação 9) e `apps.property_profile` (ação 7), complementadas por documentos do hotel.

### 19. Explicar políticas de pagamento e de cancelamento

- **Valores gerais do hotel:** `public_api.showcase` (ação 9) traz `free_cancel_days`, `cancellation_fee`, `has_cancellation_tiers`, `advance_percent`, `payment_mode` e `minimum_nights`.
- **Valores de uma reserva específica:** `payment_policy`, `advance_due` e `still_due_now` nas ações 3 e 6.
- **Prévia da multa de cancelamento de uma reserva:** a rota `kamra.api.cancellation_preview` existe, mas fica fora do escopo `guest.booking`. Com esta chave, o chatbot explica a regra geral e não calcula a multa de uma reserva específica.

### 20. Encaminhar alteração ou cancelamento à equipe

- **Sem rota no escopo `guest.booking`.** Alterar e cancelar existem no Kamra (`kamra.api.amend_stay_preview`, `kamra.api.amend_stay`, `kamra.api.cancellation_preview`, `kamra.api.cancel_reservation`), mas exigem credencial de funcionário com papel de recepção.
- **Com a chave restrita:** o chatbot registra o pedido e o encaminha à equipe por um canal fora do Kamra (e-mail, ticket ou atendimento humano). Para executar a ação diretamente, seria preciso uma segunda credencial, de recepção, usada só para essas rotas e com a verificação de identidade feita na camada do chatbot.
