---
name: automacao-comentarios
description: "Cria automações do Lilifunnels que respondem comentários com palavra-chave e levam a pessoa ao Direct (link, captura de e-mail, lista, e-mail de entrega). Use quando o usuário pedir \"comenta X que eu te mando\", automação de comentário, Direct automático ou captura de leads pelo Instagram."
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
4. Escolha a receita (abaixo) pelo que o usuário quer entregar.

## Como o Instagram deixa conversar (leia antes de montar)
- Depois do comentário sai **uma** mensagem no Direct: a resposta privada (`INSTAGRAM_RESPOSTA_COMENTARIO` com `modo: "PRIVADA"`). Qualquer outra mensagem (`INSTAGRAM_MENSAGEM` ou a pergunta de um `COLETA_DADO`) só sai **depois que a pessoa responde ou toca num botão**.
- Um passo sem `proximoPassoPadrao` encerra a automação. Termine cada caminho com `ENCERRAR`.
- **O `proximoPasso` dentro do botão não é executado.** Depois de uma mensagem com botão `POSTBACK`, o `proximoPassoPadrao` dessa mensagem tem que ser um `AGUARDAR_EVENTO`. Sem a espera, a automação termina no Direct e o toque no botão não faz nada (o salvamento recusa).
- `COLETA_DADO` envia `configColeta.mensagem` e valida a resposta seguinte. Com `mensagem` vazia ele **só espera** a resposta: use assim quando a mensagem anterior já pediu o e-mail. Logo depois da resposta privada a `mensagem` tem que ficar vazia (o salvamento recusa a pergunta ali).

## Receitas
Todas começam com o gatilho e a resposta pública:

1. **Gatilho** `GATILHO_INSTAGRAM_COMENTARIO`: `palavrasChave`, `tipoCorrespondencia` (regra abaixo), `ignorarMaiusculas: true`, `ignorarAcentos: true` e `mediaIds` / `publicacoesAgendadas`.
2. **Resposta pública** `INSTAGRAM_RESPOSTA_COMENTARIO` com `configInstagram.modo: "PUBLICA"`, `estrategiaVariacao: "ALEATORIA"` e 3 frases em `variacoes`. Sem `conteudos`.

### A · Só entregar um link
3. **Direct** `INSTAGRAM_RESPOSTA_COMENTARIO` com `modo: "PRIVADA"` e `conteudos: [{ tipo: "BOTOES", texto, botoes: [{ id, titulo, acao: "ABRIR_URL", url, rastrearClique: true }] }]`.
4. `ENCERRAR` com `motivo: "CONCLUIDO"`.

### B · Entregar por e-mail (recomendada quando o usuário quer o e-mail)
A pessoa responde o e-mail direto, sem botão para tocar. Exemplo completo na API: "Instagram comentario pedindo e-mail direto no Direct" (`POST /config/automacoes`).

3. **Direct pedindo o e-mail** `INSTAGRAM_RESPOSTA_COMENTARIO` com `modo: "PRIVADA"` e `conteudos: [{ tipo: "TEXTO", texto: "Oi! Me responde aqui com o seu melhor e-mail que eu te mando <o material>." }]`. Sem botão: o pedido tem que estar claro no texto.
4. **Coleta** `COLETA_DADO` com `configColeta: { campo: "EMAIL", mensagem: "", mensagemErro: "Hmm, esse não parece um e-mail. Manda de novo, tipo nome@dominio.com.", maximoTentativas: 2 }`. `proximoPassoPadrao` → lista; `proximoPassoSeFalso` → mensagem com o link (passo 8).
5. **Lista** `ATRIBUIR_LISTA` com `configLista: { listaId, criarContatoSeNecessario: true, atualizarContatoExistente: true, dispararAutomacoesDaLista: false }`.
6. **Confirmação** `INSTAGRAM_MENSAGEM` (liberada, porque a pessoa respondeu) com `BOTOES`: "Pronto! Mandei pro seu e-mail. Se quiser abrir agora, tá aqui" + botão `ABRIR_URL`. `proximoPassoPadrao` e `proximoPassoSeBloqueado` → e-mail.
7. **E-mail** `{ tipo: "ACAO", idTemplate, tipoTemplateHtml: "email-html" }` → `ENCERRAR` `CONCLUIDO`.
8. **Sem e-mail** `INSTAGRAM_MENSAGEM` com o link ("Sem problema! Toma direto por aqui") → `ENCERRAR` `SEM_DADOS`.

### C · Link agora e opção de receber por e-mail
3. **Direct** `INSTAGRAM_RESPOSTA_COMENTARIO` `PRIVADA` com `BOTOES`: um botão `ABRIR_URL` e um `POSTBACK` ("Receber por e-mail", `payload: "QUERO_EMAIL"`). `proximoPassoPadrao` → espera.
4. **Espera** `AGUARDAR_EVENTO` com `configEvento: { evento: "RESPOSTA_OU_POSTBACK", mensagensAceitas: ["QUERO_EMAIL"], timeoutMinutos: 1440 }`. Quem tocou segue por **`proximoPassoSeVerdadeiro`** → coleta; quem não respondeu, por `proximoPassoSeFalso` → `ENCERRAR` `SEM_RESPOSTA`.
5. **Coleta** `COLETA_DADO` com `campo: "EMAIL"` e a pergunta em `mensagem` ("Qual é o seu melhor e-mail?").
6. Lista, confirmação, e-mail e fim como em B (passos 5 a 8).

## Regras
- **Sempre** inclua a resposta pública com **3 variações**, para nenhum comentário ficar sem resposta.
- Escolha a correspondência pelo tamanho da palavra, sempre ignorando maiúsculas e acentos:
  - **Palavra curta** (até 4 letras, como "ia", "sql", "git"): `EXATA`, com as variações comuns ("ia", "ia!", "quero ia", "ia 🔥"). "Contém" com palavra curta pega comentário errado ("dia" contém "ia").
  - **Palavra longa** (5 letras ou mais, como "entrevista", "lógica", "roadmap"): `CONTEM`, com só a palavra em `palavrasChave`. Com `EXATA`, quem comenta a palavra com emojis ("entrevista 🙌🌿") ou com texto junto não recebe nada, e não dá para listar todos os emojis.
- Título de botão com até 20 caracteres; no máximo 3 botões por mensagem.
- Escreva as mensagens na língua do público (regras de texto da skill `criar-post`); sem jargão técnico.

## Erros que quebram a automação
- `modo` diferente de `PUBLICA` ou `PRIVADA` (ex.: `VARIACOES`): a resposta pública vai parar no Direct.
- Primeiro Direct como `INSTAGRAM_MENSAGEM`: o Instagram bloqueia, porque a pessoa ainda não escreveu.
- `acao: "URL"`: o certo é `ABRIR_URL`.
- Botão `POSTBACK` com o caminho em `botoes[].proximoPasso` e sem `AGUARDAR_EVENTO` depois da mensagem: a automação termina no Direct e o toque não faz nada.
- `AGUARDAR_EVENTO` com o caminho em `proximoPassoPadrao`: a pessoa toca no botão e nada acontece. O caminho vai em `proximoPassoSeVerdadeiro`.
- `COLETA_DADO` com pergunta logo depois da resposta privada: a pergunta não sai. Peça o e-mail no texto da resposta privada e deixe `mensagem` vazia (receita B), ou ponha a espera antes (receita C).
- Em `EMAIL`, um "não" conta como resposta inválida (`respostasNegativas` só vale em `CONSENTIMENTO_MARKETING`): depois de `maximoTentativas` o fluxo segue por `proximoPassoSeFalso`.

## Post agendado + automação na mesma conversa
1. Aprove e agende o post (skill `criar-post`) e guarde o `id` da publicação.
2. Monte a automação com esse `id` em `publicacoesAgendadas` e peça a aprovação dela separadamente.
3. Crie ativa: ela só começa a responder quando o post for publicado. Se o agendamento for cancelado ou falhar, a automação fica sem post (`publicacoesSemPost` em `consultar_automacao`): avise o usuário se ele perguntar pela automação.

## Instagram + e-mail
O e-mail de entrega cabe **na mesma automação** (receitas B e C); não precisa de um segundo fluxo na lista.

1. Confira `status_dominio_email`: sem `prontoParaEnviar`, a conta não envia e-mail. Nesse caso, avise o usuário e use a receita A.
2. Tenha o template (`listar_templates_email` ou `criar_template_email`, com a skill `escrever-emails`).
3. Na automação: `tipoCanal: "SEQUENCIA"` e, depois do `ATRIBUIR_LISTA`, um passo `{ tipo: "ACAO", idTemplate, proximoPassoPadrao }` (o `idTemplate` fica no próprio passo). Ele envia o template ao e-mail que a pessoa digitou no Direct.
4. Ordem: a confirmação pelo Direct (`INSTAGRAM_MENSAGEM`) vem **antes** do `ACAO`. Se a cota de e-mails do plano acabar, o `ACAO` encerra a execução e os passos depois dele não rodam.
5. Com o e-mail nesta automação, deixe `dispararAutomacoesDaLista: false` no `ATRIBUIR_LISTA`. Com `true`, os fluxos que têm a lista como gatilho também disparam, e o lead pode receber e-mail em dobro.

Use duas automações (o fluxo de e-mail da lista, skill `campanhas-email` seção 10, mais `dispararAutomacoesDaLista: true` aqui) só quando a sequência de e-mails da lista já existe ou serve a outras entradas. Cada automação criada ocupa uma vaga do plano.

## Limite do plano
Se `criar_automacao` responder que o limite de automações foi atingido, não tente de novo: diga ao usuário que o plano chegou ao limite e ofereça as saídas (upgrade, apagar uma automação que não usa, ou incluir o que falta numa automação existente com `editar_automacao`, que não ocupa vaga).

## Depois de criar
1. Confira com `consultar_automacao` que palavra-chave, posts, os modos `PUBLICA`/`PRIVADA`, as 3 respostas públicas, a espera, a coleta, a lista, o `idTemplate` e o status ficaram como aprovados. Para corrigir, use `editar_automacao` (passos sempre completos, mesmos ids) em vez de criar outra automação para a mesma palavra.
2. Peça ao usuário um teste de **outra conta** (a própria conta não dispara): comentar a palavra, responder no Direct e conferir a resposta pública, o Direct, o e-mail (e a caixa de Promoções/spam) e o contato na lista.

## Aprovação
Mostre a configuração final (palavra, posts, as 3 respostas públicas, o texto do Direct, o link, a lista, o e-mail e se fica ativa ou em rascunho) e só chame `criar_automacao` com `confirmadoPeloUsuario=true` depois de um "sim" explícito do usuário para essa configuração.
