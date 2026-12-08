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

## Post agendado + automação na mesma conversa
1. Aprove e agende o post (skill `criar-post`) e guarde o `id` da publicação.
2. Monte a automação com esse `id` em `publicacoesAgendadas` e peça a aprovação dela separadamente.
3. Crie ativa: ela só começa a responder quando o post for publicado. Se o agendamento for cancelado ou falhar, a automação fica sem post (`publicacoesSemPost` em `consultar_automacao`): avise o usuário se ele perguntar pela automação.

## Instagram + e-mail
Se o lead deve receber e-mail depois de deixar o endereço no Direct:
1. Monte antes o fluxo de e-mail da lista (skill `campanhas-email`, seção 10) e ative.
2. Nesta automação, depois da coleta do e-mail (`COLETA_DADO`), use `ATRIBUIR_LISTA` com a lista do fluxo, `criarContatoSeNecessario=true`, `atualizarContatoExistente=true` e `dispararAutomacoesDaLista=true`.
3. Mostre as duas automações juntas para aprovação, crie, e confira as duas com `consultar_automacao`.

## Depois de criar
Confira com `consultar_automacao` que palavra-chave, posts, os modos `PUBLICA`/`PRIVADA`, as 3 respostas públicas, a lista e o status ficaram como aprovados. Para corrigir, use `editar_automacao` (passos sempre completos, mesmos ids) em vez de criar outra automação para a mesma palavra.

## Aprovação
Mostre a configuração final (palavra, posts, as 3 respostas públicas, o texto do Direct, o link, a lista e se fica ativa ou em rascunho) e só chame `criar_automacao` com `confirmadoPeloUsuario=true` depois de um "sim" explícito do usuário para essa configuração.
