---
name: campanhas-email
description: "Cria, testa, agenda, confere, corrige e mede campanhas e sequências de e-mail do Lilifunnels, inclusive e-mails disparados por leads do Instagram. Use quando o usuário pedir e-mail para a lista, campanha, promoção, sequência, lembrete, último dia, reenvio, mudar horário ou ver resultado dos e-mails."
---

# Lilifunnels · Campanhas e sequências de e-mail

Leia antes a skill `usar-lilifunnels` (regras de confirmação). Fale sem jargão técnico com o usuário.

## 0. Confira o domínio de envio (antes de tudo)
A conta só envia e-mail com um domínio próprio registrado e verificado na AWS pelo Lilifunnels.
1. Chame `status_dominio_email`.
2. **`prontoParaEnviar=true`**: siga. Diga qual remetente vai aparecer (`remetente` e `nomeRemetente`) e sugira nome de pessoa ("Ana | Marca") se estiver só a marca.
3. **`prontoParaEnviar=false`** ou nenhum domínio: não agende nada, nem o teste. Explique em uma ou duas frases que falta registrar e verificar o domínio de e-mail e mande para https://www.lilifunnels.com/settings/domains. Se o status for `PENDING_DNS` ou `VERIFYING`, diga que faltam os registros de DNS mostrados nessa página (ou que a verificação ainda está em andamento) e que pode levar algumas horas. `FAILED`: peça para conferir os registros e verificar de novo. Enquanto isso, dá para escrever os e-mails e criar os templates.
4. Se a ferramenta não existir, pergunte se o domínio já está verificado em https://www.lilifunnels.com/settings/domains antes de agendar.

## 1. Entenda a oferta antes de escrever
- Se houver página de venda, leia. Preço, parcelamento, prazo, bônus, garantia e "reajuste" saem da página ou do usuário — nunca de suposição.
- Se a página não bater com o que o usuário disse (preço diferente, sem data final, sem menção a reajuste), avise e pergunte qual vale antes de escrever. Páginas podem vir em cache: o que o usuário vê na tela vale mais.
- Depoimentos, nomes de alunos e resultados só com dado real (vídeo, print, texto do usuário). Se não conseguir abrir um link, diga e peça o resumo.

## 2. Escolha o público
1. `listar_listas`. Sugira as listas pelo nome e deixe de fora listas de teste, de exclusão ("excluir", "descadastro") e de outros produtos. Pergunte se houver dúvida.
2. Cada campanha vai para **uma** lista. Quem está em duas listas recebe duas vezes: avise e ofereça reduzir às listas principais ou usar `criar_automacao` com `filtroTags` (por exemplo `nenhuma` com a tag de quem já comprou).
3. Para dizer o tamanho da lista, use `listar_leads` com `listaId` ou `quantidadeContatosListaGatilho` de `listar_automacoes`; não invente.

## 3. Escreva o e-mail (template)
Para escolher tom, formato, tamanho do assunto e fugir da aba Promoções, escreva primeiro com a skill `escrever-emails`. Aqui ficam só as regras do template.
1. `listar_templates_email` para reaproveitar voz, assinatura, layout e padrão de links da conta.
2. Monte para `criar_template_email`:
   - `titulo` interno com campanha e posição (ex.: "Fim de ano - E1 Abertura").
   - `subject` curto (até ~50 caracteres), específico, com curiosidade, número ou prazo. Ofereça 2–3 opções e diga qual recomenda e por quê. O nome do produto sozinho no assunto rende pouco.
   - **Como a campanha monta o e-mail:** o corpo enviado é o `bodyTemplate`. Cada linha vira um parágrafo dentro do layout padrão da conta (logo, rodapé e link de descadastro). Mantenha o campo `html` igual ao texto: assim o corpo fica como você escreveu, uma ideia por linha. (Se o `html` vier diferente do texto e com tags, a versão nova do conector usa o `html` como corpo, numa linha só.) O logo da empresa entra sozinho no topo: não coloque o logo no texto.
   - `bodyTemplate`: uma ideia por linha (`\n`). Pode usar HTML simples dentro da linha: `<strong>` para preço e prazo, `<s>` para o preço antigo e um link como botão: `<a href="URL" style="display:inline-block;background:#673de6;color:#ffffff;padding:14px 22px;border-radius:6px;font-weight:bold;text-decoration:none">Texto do botão</a>`. Nada de tabelas ou `<div>` com layout próprio.
   - `formato` HTML.
   - `destinationUrlTemplate` e links com UTM própria por e-mail: `utm_source=email&utm_medium=email&utm_campaign=<campanha>&utm_content=<e1-abertura>`. Assim dá para comparar e-mails e horários no analytics.
   - Nome do contato: escreva `{{nome}}` (o Lilifunnels grava `[NOME]` como `{{nome}}`; sem nome, sai "aluno(a)"). **Confira no e-mail de teste**: se chegar "{{nome}}" escrito, a conta ainda não tem a personalização em campanhas — tire o nome da saudação ("Oi!") antes de agendar para as listas reais.
   - Aba Promoções do Gmail é o destino normal de e-mail com preço e botão. Para quem quiser mais chance na caixa principal: tom de conversa, poucas linhas de oferta, um link só.
3. Mostre assunto, pré-cabeçalho e texto para aprovação. O template não envia nada.

## 4. Teste antes da lista real
Agende primeiro para a lista de testes da conta, poucos minutos à frente, e peça ao usuário para conferir caixa de entrada, layout no celular, links e assunto. Só depois agende para as listas reais.

## 5. Agende
**E-mail único para uma lista** → `agendar_campanha_email` com `nome`, `listaId`, `templateId` e `agendarPara` (`yyyy-MM-ddTHH:mm`, fuso da conta, sempre no futuro).

**Casos avançados** (filtro de tags, `dataLead`, cupom) → `criar_automacao` com a configuração completa:
- `nome`, `ativa` (`false` = rascunho), `tipoAutomacao: CAMPANHA`, **`tipoCanal: EMAIL`** (obrigatório), `idListaGatilho`, `dataInicio` (`yyyy-MM-dd`), **`horaInicio`** (`HH:mm`, relógio America/Sao_Paulo — sem ela a campanha fica liberada desde 00:00 e sai no primeiro minuto do dia), `notificarListaAnterior: false`;
- `passos: [{ "id": "email", "tipo": "ACAO", "idTemplate": "<id>", "tipoTemplateHtml": "email-html" }]`;
- campos que não usar vão como `null`.

Horário: não há dado de "melhor hora de abertura" por padrão. Se o usuário perguntar, diga isso e proponha variar a hora entre os e-mails da sequência e comparar em `metricas_campanhas` + UTM.

## 6. Confira o que ficou gravado (obrigatório)
Logo depois de agendar, chame `consultar_automacao` com o id devolvido e confira: `ativa=true`, `tipoAutomacao=CAMPANHA`, `tipoCanal=EMAIL`, `dataInicio`, `horaInicio`, `idListaGatilho` e `passos[0].idTemplate` iguais ao aprovado, e `disparadaEm` vazio.
- **Tudo certo**: diga ao usuário o horário e a lista confirmados.
- **Algo diferente** (horário sumiu, ficou inativa, canal vazio): não agende mais nada. Diga exatamente quais campos mudaram. Pode haver outro sistema alterando as automações da conta (por exemplo, uma versão antiga do servidor ainda ligada); oriente a verificar antes de continuar.
- Depois do horário, consulte de novo: `disparadaEm` preenchido = disparou. Se a campanha virou inativa sem `disparadaEm`, alguém ou algo desligou: avise.

## 7. Corrija sem recriar
- **Horário, data, lista, nome, ativa, filtros** → `editar_automacao` com `automacaoId` e só os campos que mudam em `alteracoes` (ex.: `{ "dataInicio": "2026-12-02", "horaInicio": "10:00", "ativa": true, "tipoCanal": "EMAIL" }`). Campanhas antigas sem canal exigem `tipoCanal` na edição.
- **Passos** → `passos` com a lista **completa** (substitui todos; mantenha os ids).
- **Texto do e-mail** → `atualizar_template_email` com o template completo. Muda os próximos envios de **todas** as campanhas que usam o template. Para mudar só uma, crie outro template e troque o `idTemplate` nos passos com `editar_automacao`.
- Data/hora já passada com `ativa=true` dispara no próximo minuto: avise antes.
- **Campanha já disparada** (`disparadaEm` preenchido) não pode ser editada nem reenviada: crie uma nova campanha (o Lilifunnels evita reenviar para quem já recebeu na mesma campanha).
- **Cancelar** antes do disparo → `alterar_status_automacao` com `ativa=false`. Depois que começou, não dá para recolher.
- Sempre confira de novo com `consultar_automacao` depois de editar.

## 8. Sequências
- Planeje todos os e-mails numa tabela: data, tema, assunto, horário, objetivo (abertura, prova social, objeção, lembrete, último dia). Ancore no prazo real da oferta e evite datas como 24–25/12 e 31/12 à noite, a menos que o usuário queira.
- Aprovação da sequência inteira libera criar os templates; cada agendamento para listas reais ainda segue a regra de confirmação.
- Uma campanha por e-mail e por lista, com nome padronizado: "<Campanha> - E<n> <tema> - <lista>".
- Jornada que começa quando o contato entra numa lista (boas-vindas, entrega de material, nutrição) é `FLUXO`, não campanha: `idListaGatilho`, `ENTRADA_LISTA` → `ACAO` (e-mail) → `ESPERA` (`minutosEspera`) → `LEITURA`/`CLIQUE` com caminhos verdadeiro/falso → `TROCA_LISTA` ou próximo e-mail. `notificarListaAnterior=true` envia para quem já está na lista: só com confirmação forte e quantidade estimada.

### Passos que dá para usar num fluxo (sugira os que servem ao objetivo)
Quem monta um funil raramente sabe que estes passos existem. Ao propor um fluxo, ofereça os que resolvem o objetivo do usuário, um por um, com o porquê em uma frase.

| Passo | O que faz | Quando sugerir |
|---|---|---|
| `ENTRADA_LISTA` / `ENTRADA_TAG` | Primeiro passo: marca o início (lista em `idListaGatilho`, tag em `idTagGatilho`) | Sempre, no começo |
| `ACAO` | Envia o e-mail `idTemplate` | Cada e-mail da sequência |
| `ESPERA` | Pausa `minutosEspera` (1440 = 1 dia) | Entre e-mails; **sempre antes** de `LEITURA`/`CLIQUE` |
| `LEITURA` | Abriu o e-mail? Sim → `proximoPassoSeVerdadeiro`; não → `proximoPassoSeFalso`. `idPassoReferencia` aponta o e-mail (sem ele, vale o último da automação) | Reenviar com outro assunto para quem não abriu |
| `CLIQUE` | Clicou no link do e-mail? Mesmos caminhos | Separar interessados; lembrete para quem não clicou |
| `TROCA_LISTA` | Coloca a pessoa em `novaLista`. Lista EXCLUSIVA tira da exclusiva anterior; LIVRE soma. Não inicia os fluxos da lista nova | Mover quem clicou para "Interessados", quem terminou para "Concluíram" |
| `ADICIONAR_TAG` / `REMOVER_TAG` | Marca ou desmarca a tag `tagId` (de `listar_tags`, ou nova com `criar_tag`) | Registrar interesse ("clicou-oferta") para filtrar campanhas depois |
| `POSSUI_TAG` | Tem a tag? Caminhos verdadeiro e falso (os dois obrigatórios) | Pular quem já comprou antes do e-mail de venda |
| `WHATSAPP` | Envia o template de WhatsApp `idTemplate` (criado no painel) | Lembrete de evento, só se a conta usa WhatsApp no Lilifunnels |

A verificação de `LEITURA` e `CLIQUE` é feita no momento em que o passo roda: sem uma `ESPERA` antes, quase todo mundo cai em "não abriu". Antes de criar uma tag, confira em `listar_tags` se já existe uma com o mesmo sentido; tag nova sai de `criar_tag`, com o nome aprovado pelo usuário (curto, em minúsculas, com hífen: "clicou-oferta", "cliente").

Combinações prontas para sugerir:
- **Quem não abriu:** `ACAO` (e-mail 1) → `ESPERA` 2 dias → `LEITURA` → não: `ACAO` (mesmo conteúdo, outro assunto); sim: segue a sequência.
- **Quem clicou:** `ACAO` (e-mail com a oferta) → `ESPERA` 1 dia → `CLIQUE` → sim: `TROCA_LISTA` "Interessados" ou `ADICIONAR_TAG`; não: `ACAO` lembrete.
- **Não vender para quem já comprou:** `POSSUI_TAG` "cliente" → não: `ACAO` oferta; sim: pula para o e-mail seguinte da sequência (os dois caminhos são obrigatórios).
- **Formulário em etapas:** veja a skill `formularios` (lista de quem começou e de quem concluiu).

## 9. Resultado
`metricas_campanhas` com período e, se quiser, `campanhaId`: enviados, entregues, aberturas e cliques por canal. Calcule as taxas em código (abertura = aberturas ÷ entregues; clique = cliques ÷ entregues), compare os e-mails da sequência entre si e lembre que abertura é subestimada (bloqueio de imagens). Vendas e cliques por e-mail exato vêm das UTMs no analytics do site.

## 10. Instagram + e-mail
Quando o lead vem de comentário ou Direct:

- **Um e-mail de entrega só:** ele cabe na própria automação do Instagram (passo `ACAO` depois da captura, `tipoCanal: "SEQUENCIA"`), sem fluxo na lista. Siga a skill `automacao-comentarios`, seção "Instagram + e-mail".
- **Sequência de vários e-mails**, ou uma lista que recebe leads de outras entradas: use o fluxo da lista, pelos passos abaixo. São duas automações, e cada uma ocupa uma vaga do plano.

1. Crie o(s) template(s) de e-mail (seção 3).
2. Crie o `FLUXO` de e-mail com `idListaGatilho` = lista onde o lead vai entrar, `ENTRADA_LISTA` → `ACAO` (entrega do material) → `ESPERA` → próximos e-mails. Ative e confira.
3. Crie a automação do Instagram (skill `automacao-comentarios`) com a coleta do e-mail e o passo `ATRIBUIR_LISTA` para essa lista, com `dispararAutomacoesDaLista=true`, senão o e-mail não sai.
4. Confira as duas com `consultar_automacao` e peça um teste com um comentário real de outra conta. Resultado: `contatos_instagram` (capturas) e `metricas_campanhas` (e-mails).
5. Para quem já é lead e não passou pelo fluxo, use uma campanha para a lista (seções 5–6).
