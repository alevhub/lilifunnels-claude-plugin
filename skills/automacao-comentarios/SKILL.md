---
name: automacao-comentarios
description: Cria automações do Lilifunnels que respondem comentários com palavra-chave e levam a pessoa ao Direct (link, captura de e-mail, lista). Use quando o usuário pedir "comenta X que eu te mando", automação de comentário, Direct automático ou captura de leads pelo Instagram.
---

# Lilifunnels · Automação de comentários

Monte a automação "comentou a palavra → resposta pública → Direct → captura do lead" com as ferramentas do conector LiliFunnels.

## Antes de criar
1. `listar_automacoes`: veja se já existe automação para a mesma palavra e para os mesmos posts.
2. Escolha onde a automação vale:
   - post já publicado: `listar_posts` e o `id` em `mediaIds`;
   - post agendado no Lilifunnels (ainda não publicado): o `id` que `publicar_instagram` devolveu, ou de `listar_publicacoes`, em `publicacoesAgendadas`. Quando o post sair, o Lilifunnels liga a automação ao post sozinho; até lá ela não dispara;
   - todos os posts: `qualquerPublicacao=true`, só se o usuário pedir.
3. `listar_listas`: escolha a lista onde o lead entra quando deixar o e-mail. Se nenhuma servir, ofereça criar uma com `criar_lista` (mostre o nome e espere o "sim").

## Regras
- **Sempre** inclua a resposta pública no comentário com **3 variações** (estratégia aleatória), para nenhum comentário ficar sem resposta.
- Escolha a correspondência pelo tamanho da palavra, sempre ignorando maiúsculas e acentos:
  - **Palavra curta** (até 4 letras, como "ia", "sql", "git"): `EXATA`, com as variações comuns ("ia", "ia!", "quero ia", "ia 🔥"). "Contém" com palavra curta pega comentário errado ("dia" contém "ia").
  - **Palavra longa** (5 letras ou mais, como "entrevista", "lógica", "roadmap"): `CONTEM`, com só a palavra em `palavrasChave`. Com `EXATA`, quem comenta a palavra com emojis ("entrevista 🙌🌿") ou com texto junto não recebe nada, e não dá para listar todos os emojis.
- Direct com botão de link (até 20 caracteres no título) e, se o usuário quiser leads, um segundo botão de postback ("Me avisa por e-mail") que leva à coleta do e-mail e à entrada na lista.
- A resposta privada ao comentário (`modo: "PRIVADA"`) só pode ser enviada uma vez. Mensagens seguintes dependem de a pessoa responder: deixe a coleta de e-mail depois de uma espera por resposta ou postback.
- Escreva as mensagens na língua do público (regras de texto da skill `criar-post`); sem jargão técnico.

## Formato dos passos (siga exatamente o modelo "instagram-link-comentario")
Fluxo: `GATILHO_INSTAGRAM_COMENTARIO` → resposta pública → resposta privada → `ENCERRAR`.

1. **Gatilho** `GATILHO_INSTAGRAM_COMENTARIO`: `palavrasChave`, `tipoCorrespondencia` (`EXATA` ou `CONTEM`, conforme a regra da palavra-chave), `ignorarMaiusculas: true`, `ignorarAcentos: true` e `mediaIds` / `publicacoesAgendadas`.
2. **Resposta pública** `INSTAGRAM_RESPOSTA_COMENTARIO` com `configInstagram.modo: "PUBLICA"`, `estrategiaVariacao: "ALEATORIA"` e as 3 frases em `variacoes`. **Sem `conteudos`.**
3. **Direct** `INSTAGRAM_RESPOSTA_COMENTARIO` (não `INSTAGRAM_MENSAGEM`) com `modo: "PRIVADA"` e `conteudos: [{ tipo: "BOTOES", texto, botoes: [{ id, titulo, acao: "ABRIR_URL", url, rastrearClique: true }] }]`. Botão de postback: `acao: "POSTBACK"` com `payload`.
4. **Fim** `ENCERRAR` com `configEncerramento.motivo: "CONCLUIDO"`.

Erros que quebram a automação:
- `modo` diferente de `PUBLICA` ou `PRIVADA` (ex.: `VARIACOES`): a resposta pública vai parar no Direct.
- Primeiro Direct como `INSTAGRAM_MENSAGEM`: o Instagram bloqueia, porque a pessoa ainda não escreveu. Use `INSTAGRAM_MENSAGEM` só depois de um `AGUARDAR_EVENTO` (a pessoa respondeu ou clicou num postback).
- `acao: "URL"`: o certo é `ABRIR_URL`.
- `AGUARDAR_EVENTO` sem `proximoPassoSeVerdadeiro`: a pessoa clica no botão e nada acontece.

## Post agendado + automação na mesma conversa
1. Aprove e agende o post (skill `criar-post`) e guarde o `id` da publicação.
2. Monte a automação com esse `id` em `publicacoesAgendadas` e peça a aprovação dela separadamente.
3. Crie ativa: ela só começa a responder quando o post for publicado. Se o agendamento for cancelado ou falhar, a automação fica sem post (`publicacoesSemPost` em `consultar_automacao`): avise o usuário se ele perguntar pela automação.

## Captura do e-mail no Direct
Depois da resposta privada com o botão de postback, o fluxo continua assim:

1. `AGUARDAR_EVENTO` com `configEvento: { evento: "RESPOSTA_OU_POSTBACK", mensagensAceitas: ["<payload do botão>"], timeoutMinutos }`. O caminho de quem clicou vai em **`proximoPassoSeVerdadeiro`** (com `proximoPassoPadrao` o fluxo para na espera); o de quem não respondeu, em `proximoPassoSeFalso`, apontando para um `ENCERRAR` com motivo `SEM_RESPOSTA`.
2. `COLETA_DADO` com `configColeta: { campo: "EMAIL", mensagem, mensagemErro, maximoTentativas }`. `proximoPassoPadrao` segue com o e-mail válido; `proximoPassoSeFalso` vai para um `ENCERRAR` com motivo `SEM_DADOS`.
3. `ATRIBUIR_LISTA` com `configLista: { listaId, criarContatoSeNecessario: true, atualizarContatoExistente: true, dispararAutomacoesDaLista }`.
4. `INSTAGRAM_MENSAGEM` com a entrega (agora liberada, porque a pessoa já escreveu) e `ENCERRAR` com motivo `CONCLUIDO`.

## Instagram + e-mail
O e-mail de entrega cabe **na mesma automação**; não precisa de um segundo fluxo na lista.

1. Confira `status_dominio_email`: sem `prontoParaEnviar`, a conta não envia e-mail. Nesse caso, avise o usuário e monte a automação só com o Direct.
2. Tenha o template (`listar_templates_email` ou `criar_template_email`, com a skill `escrever-emails`).
3. Na automação: `tipoCanal: "SEQUENCIA"` e, depois do `ATRIBUIR_LISTA`, um passo `{ tipo: "ACAO", idTemplate, proximoPassoPadrao }`. Ele envia o template ao e-mail que a pessoa digitou no Direct.
4. Ordem: a entrega pelo Direct (`INSTAGRAM_MENSAGEM`) vem **antes** do `ACAO`. Se a cota de e-mails do plano acabar, o `ACAO` encerra a execução e os passos depois dele não rodam.
5. Com o e-mail nesta automação, deixe `dispararAutomacoesDaLista: false` no `ATRIBUIR_LISTA`. Com `true`, os fluxos que têm a lista como gatilho também disparam, e o lead pode receber e-mail em dobro.

Use duas automações (o fluxo de e-mail da lista, skill `campanhas-email` seção 10, mais `dispararAutomacoesDaLista: true` aqui) só quando a sequência de e-mails da lista já existe ou serve a outras entradas. Cada automação criada ocupa uma vaga do plano.

## Limite do plano
Se `criar_automacao` responder que o limite de automações foi atingido, não tente de novo: diga ao usuário que o plano chegou ao limite e ofereça as saídas (upgrade, apagar uma automação que não usa, ou incluir o que falta numa automação existente com `editar_automacao`, que não ocupa vaga).

## Depois de criar
Confira com `consultar_automacao` que palavra-chave, posts, os modos `PUBLICA`/`PRIVADA`, as 3 respostas públicas, a lista e o status ficaram como aprovados. Para corrigir, use `editar_automacao` (passos sempre completos, mesmos ids) em vez de criar outra automação para a mesma palavra.

## Aprovação
Mostre a configuração final (palavra, posts, as 3 respostas públicas, o texto do Direct, o link, a lista e se fica ativa ou em rascunho) e só chame `criar_automacao` com `confirmadoPeloUsuario=true` depois de um "sim" explícito do usuário para essa configuração.
