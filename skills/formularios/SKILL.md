---
name: formularios
description: "Cria e acompanha formulários de captura do Lilifunnels (uma tela ou em etapas, com caminhos por resposta) que colocam quem responde numa lista e iniciam o funil ao concluir, inclusive a separação entre quem começou e quem terminou. Use quando o usuário pedir formulário, inscrição, cadastro, quiz, pesquisa, aplicação, página de captura ou quiser ver as respostas de um formulário."
---

# Lilifunnels · Formulários de captura

Monte formulários com `criar_formulario` e acompanhe com `listar_formularios`, `consultar_formulario` e `respostas_formulario`.

## 1. Entenda o objetivo
Pergunte, uma coisa por vez e com sugestão:
- **Para quê:** inscrição em evento, material gratuito, aplicação para mentoria, pesquisa, orçamento.
- **Onde fica:** o site do usuário (`settings.allowedDomain`, só o domínio, para ninguém copiar o formulário para outro site).
- **O que acontece depois:** mensagem de sucesso (`successMessage`) ou ir para uma página (`redirectUrl`, https).
- **Resposta repetida:** `allow` (várias), `block` (uma por e-mail; inscrição única) ou `overwrite` (a nova substitui; cadastro que a pessoa atualiza).

## 2. Uma tela ou em etapas?
- **Uma tela** (até 4 campos): material gratuito, newsletter, inscrição simples.
- **Em etapas** (`steps`): mais de 4 perguntas, qualificação, quiz, aplicação. Uma ideia por etapa, o **e-mail na primeira**.
- **Caminhos por resposta:** quando parte das pessoas não precisa de uma etapa (ex.: "Você já tem empresa?" → não: pula a etapa de CNPJ). `next` é `{default, branches: [{if: {field, equals}, goTo}]}`; sem `next`, segue para a próxima etapa.

Sugira etapas quando o formulário for longo: cada etapa curta aumenta a chance de a pessoa terminar, e quem deixa o e-mail na primeira já vira contato.

## 3. Campos
- `email` (tipo `email`, obrigatório): identifica o contato.
- Ids que preenchem o cadastro: `nome` (tipo `fullname`), `telefone` (tipo `phone`, `normalization: "e164"`, `defaultCountry: "BR"`), `cpf`, `nomeEmpresa`, `cargo`, `cnpjEmpresa`, `siteEmpresa` (`normalization: "https_if_missing"`). Outros ids ficam só nas respostas.
- Escolhas: `select` (uma) e `checkbox` (várias, com `minItems` e `exclusiveValues` para "nenhuma das anteriores"), sempre com `options`.
- `text-block` para explicar algo entre perguntas (sem resposta).
- Textos curtos, na língua do público; placeholder com exemplo real ("nome@empresa.com").

## 4. Lista e funil: quem começou × quem terminou
Num formulário em etapas, quem deixa o e-mail **já entra na lista**, mesmo sem terminar; as automações da lista só começam quando a pessoa **conclui**. Ofereça ao usuário separar os dois grupos:

1. Duas listas **EXCLUSIVA** (`criar_lista`): "<Formulário> · começaram" e "<Formulário> · concluíram".
2. O formulário manda para "começaram" (`settings.listId`).
3. Um `FLUXO` com `idListaGatilho` = "começaram": `ENTRADA_LISTA` → `TROCA_LISTA` (`novaLista` = "concluíram") → `ACAO` (e-mail de confirmação ou entrega) → o resto do funil.

Lista EXCLUSIVA tira a pessoa da exclusiva em que ela estava antes. Se o usuário já organiza clientes em listas exclusivas, avise; com listas LIVRE a pessoa não sai de "começaram" e a separação não acontece (aí crie uma tag "concluiu-<formulário>" com `criar_tag`, use `ADICIONAR_TAG` no lugar da troca e filtre por ela).

Resultado: "começaram" fica só com quem **não terminou** (pronta para um lembrete ou uma campanha "faltou pouco") e "concluíram" com quem terminou. A troca não dispara as automações da lista "concluíram": ponha o funil inteiro neste mesmo fluxo.

Se o usuário quiser um lembrete automático para quem não terminou, explique que hoje isso sai como campanha para a lista "começaram" (skill `campanhas-email`), não sozinho.

Na hora de montar o fluxo, ofereça os outros passos que servem ao objetivo (espera, abriu ou não abriu, clicou ou não clicou, tags): tabela na skill `campanhas-email`, seção 8.

## 5. Aprovação e criação
Mostre o formulário pronto para aprovar: título, etapas com os campos de cada uma (e os caminhos), lista, o que acontece depois de enviar, política de resposta repetida e domínio. Só depois de um "sim" explícito chame `criar_formulario` com `confirmadoPeloUsuario=true`. Na mesma conversa, listas e fluxo têm aprovação própria.

Depois:
1. Confira com `consultar_formulario`.
2. Diga que o link e o código para colocar no site ficam no painel do Lilifunnels.
3. Peça um teste real: responder até o fim com um e-mail próprio e conferir a lista e o e-mail do funil; responder só a primeira etapa com outro e-mail e conferir que ele ficou em "começaram" sem receber o funil.

## 6. Editar
`editar_formulario` substitui a configuração inteira: parta do que `consultar_formulario` devolveu, mude só o que foi pedido e envie tudo. Campo omitido some do formulário. Respostas antigas continuam.

## 7. Resultados
- `listar_formularios`: visualizações, envios concluídos e conversão de cada formulário.
- `respostas_formulario`: as respostas, com nome, e-mail e telefone mascarados (não tente reconstruir).
- Conversão baixa num formulário em etapas: compare o tamanho da lista "começaram" (`listar_leads` com `listaId`) com os envios concluídos para ver quantos pararam no meio, e sugira encurtar ou dividir a etapa mais longa.
