# Fluxos de Automação N8N para Gerenciamento de Chamados GLPI

Este repositório contém dois fluxos de automação para a ferramenta [n8n](https://n8n.io/), integrados com o sistema GLPI. Eles automatizam a extração, tratamento e criação de chamados a partir de e-mails, incluindo validação, agrupamento, notificações e controle de duplicidade.

---

## Fluxo 1: Busca de Chamados e Notificação

### Objetivo
Extrair automaticamente informações relevantes de e-mails recebidos, organizar os dados, agrupar chamados repetidos, e enviar notificações via e-mail e Microsoft Teams.

### Componentes Principais
- **Schedule Trigger:** Executa o fluxo periodicamente (a cada 20 minutos, das 7h às 18h, dias úteis).
- **Get Emails (Microsoft Outlook):** Busca e-mails nas últimas 24 horas de remetentes filtrados.
- **Filter & Extract Data:** Código JavaScript para extrair do corpo do e-mail:
  - Assunto (título do chamado)
  - Descrição da tabela de conteúdo
  - Conteúdo adicional (histórico)
  - Primeiro link encontrado no portal
  - Lista de e-mails completos envolvidos (remetente, destinatários)
- **Une se titulo repetido:** Agrupa chamados pelo título, une descrições sanitizadas e concatena links, além de consolidar e-mails únicos.
- **HTTP Request:** Envia os dados processados para o webhook do Fluxo 2 para criação de chamado no GLPI.
- **Check Webhook Response:** Valida a resposta do webhook (sucesso, duplicado ou erro).
- **Prepare Email Data:** Prepara dados para notificação, ajusta lista de e-mails incluindo exclusões e inclusões.
- **Notifica por email:** Envia confirmação por e-mail a todos os envolvidos no chamado.
- **Notifica Teams:** Envia notificação formatada ao grupo Microsoft Teams.

### Fluxo resumido
1. Captura e-mails da caixa do Outlook (24h, remetente filtrado).
2. Extrai e sanitiza partes do e-mail, incluindo links e e-mails.
3. Agrupa e unifica chamados repetidos pelo título.
4. Chama endpoint para criação de chamado no GLPI.
5. Notifica solicitantes e time via e-mail e Teams.

---

## Fluxo 2: Webhook para Criação de Chamado no GLPI

### Objetivo
Receber dados via webhook para criar os chamados no GLPI, incluindo validações de segurança, controle de duplicidade e resposta padronizada para o Fluxo 1.

### Componentes Principais
- **Webhook Trigger:** Espera requisição HTTP POST para iniciar o processo.
- **Chave de acesso:** Valida chaves API permitidas para segurança.
- **Verifica Chave:** Código que valida chave e dados obrigatórios (título, descrição, id_entidade). Retorna erros claros caso necessário.
- **Obter Session Token GLPI:** Faz login via API para obter token de sessão necessário para requisições autenticadas.
- **Mescla:** Combina dados do token com payload recebido.
- **Monta_Busca:** Monta pesquisa para verificar existência de chamados similares no GLPI (busca por título e começo da descrição).
- **Pesquisar Chamado:** Realiza a busca no GLPI.
- **Verifica Duplicidade por Descrição:** Verifica se há chamado duplicado baseado na descrição.
- **If:** Controla o fluxo para tratamento de duplicidade.
- **Duplicado:** Retorna resposta JSON indicando chamado duplicado.
- **Preenche chamado:** Prepara dados e mapeia para formato da API GLPI, incluindo campos opcionais.
- **Criar Chamado GLPI:** Requisição para criar o chamado no GLPI.
- **ok:** Retorna JSON de sucesso com id do chamado criado.
- **RespondToWebhook nodes:** Retornam status apropriados conforme resultado (erro, duplicado, sucesso).

### Fluxo resumido
1. Recebe dados via HTTP POST com autenticação por chave.
2. Valida dados obrigatórios para criação.
3. Busca chamados similares para evitar duplicidade.
4. Se duplicado, responde com ID de chamado existente.
5. Se não duplicado, cria chamado no GLPI via API.
6. Retorna resultado do processo.

---

## Integração Entre os Fluxos

- O Fluxo 1 coleta e processa os e-mails, chamando o webhook do Fluxo 2 para criar o chamado.
- O Fluxo 2 gerencia a criação do chamado remoto no GLPI, prevenindo duplicidade e retornando resultado.
- O Fluxo 1 utiliza essa resposta para envio das notificações para envolvidos.

---

## Variáveis e Configurações a Ajustar

- Endpoints e tokens do GLPI (`<GLPI-BASE-URL>`, `<GLPI-APP-TOKEN>`, `<GLPI-USER-TOKEN>`)
- URLs e chaves do webhook (`<WEBHOOK-URL>`, `<X-API-KEY>`)
- IDs internos para entidades, categorias, grupos, tipos e status no GLPI
- E-mails para filtro e notificações (`<EMAIL-REMETENTE-FILTRO>`, `<EMAIL-CCO>`, listas de inclusão e exclusão)
- IDs do Microsoft Teams chat e credenciais

---

## Tecnologias e Recursos Utilizados

- n8n como orquestrador de automação
- Microsoft Outlook para leitura e envio de e-mails
- Microsoft Teams para notificações em grupo
- GLPI via API REST para gerenciamento de chamados
- JavaScript para lógica de extração, agrupamento e validação
- JSON para intercâmbio de dados via API e webhook

---

## Como usar

1. Ajustar todas as variáveis de URL, tokens e IDs conforme seu ambiente GLPI e contas Microsoft.
2. Importar os dois fluxos N8N.
3. Ativar os fluxos e testar o disparo automático de e-mails e criação de chamados.
4. Monitorar logs e ajustar filtros e campos conforme necessidade.

---

Este conjunto automatiza de forma eficiente a transformação de e-mails em chamados gerenciáveis no GLPI, com controle de duplicidade e notificações para a equipe responsável e solicitantes.
