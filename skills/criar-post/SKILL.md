---
name: criar-post
description: "Cria posts e carrosséis de Instagram com o Lilifunnels, do texto à arte na identidade da marca, com prévia, aprovação, publicação ou agendamento. Use quando o usuário pedir um post, carrossel, capa, legenda ou para publicar ou agendar no Instagram."
---

# Lilifunnels · Criar post

Do pedido à publicação: texto na língua do público, arte na identidade da marca, prévia, aprovação e publicação. Use as regras da skill `usar-lilifunnels`.

## 1. Entender o post
Em 4 linhas, antes de escrever:
- **Para quem:** a pessoa, em uma frase concreta ("dona de loja que vende pelo Instagram e responde tudo sozinha").
- **Objetivo:** alcance (envios), autoridade (salvamentos), conexão ou venda.
- **Ideia central:** o que a pessoa deve lembrar, em até 12 palavras.
- **Prova:** número, print ou exemplo real que sustenta a ideia (só use o que o usuário deu ou o que veio das ferramentas).

Se faltar algo que muda o post (tema, objetivo, oferta), pergunte uma vez.

## 2. Escrever
**Capa / primeira frase**
- Até 10 palavras, falando da cena ou do resultado do leitor, nunca do recurso ou da ferramenta.
- Teste dos 2 segundos: alguém do público, sem conhecer o produto, entende para quem é e o que ganha?
- Escreva 3 opções de tipos diferentes (pergunta, cena, número, "como" com obstáculo) e recomende uma.
- Evite: "Você sabia", "Neste post", "incrível", "revolucionário", emoji no título, termos técnicos que o público não usa.

**Slides (carrossel)**
- Uma ideia por slide, título curto e até 40 palavras.
- Estrutura: capa → problema ou cena → 3 a 7 passos, erros ou exemplos → síntese que dá vontade de salvar → CTA.
- Cada slide termina puxando para o próximo.

**Legenda**
- Primeira linha diferente da capa, até 125 caracteres.
- Corpo em parágrafos de 1 a 3 linhas, escrito como se fala.
- **Um** CTA. "Comenta [PALAVRA]" só se existir ou for criada a automação (skill `automacao-comentarios`); senão, peça para salvar ou enviar.
- Até 5 hashtags, específicas do assunto.

## 3. Arte
1. **Identidade:** use o Design System da marca, se existir; senão, pergunte ou extraia cores e fontes dos posts recentes. Use só essas cores (fundo, texto e um acento em até 3 palavras) e no máximo 2 fontes.
2. **Fotos:** `listar_midias` traz fotos, logos (`logoMarca`) e vídeos da conta. Em perfil com rosto, a capa leva a pessoa (40–70% da arte). Sem a foto certa, peça para enviar pelo painel do Lilifunnels (Mídias) ou escolha um layout sem foto — nunca deixe o espaço da foto vazio.
3. **Composição:** 1080×1350, margens de 80 px nas laterais e 100 px em cima e embaixo, manchete de 90 a 180 px, texto nunca abaixo de 28 px, rosto e título centralizados na horizontal. Logo com fundo branco vai recortado em círculo (`border-radius:50%`, `object-fit:cover`).
4. **Gerar:** uma página HTML completa por slide em `renderizar_arte`, com `formato` e a `legenda` final. Imagens só das `urlPublica` de `listar_midias` ou de `preparar_upload_midia` (fotos que estão no computador do usuário) ou data URI pequeno; fontes do Google Fonts; sem JavaScript.
5. **Conferir as miniaturas** que voltam: texto cortado, imagem que não carregou, contraste, logo, erro de digitação. Corrija e gere de novo antes de mostrar.

## 4. Prévia e aprovação (obrigatória)
**Nenhum post é publicado ou agendado sem passar pela prévia.** `publicar_instagram` exige o `previaId` e recusa a chamada se as imagens ou a legenda forem diferentes das mostradas.

- **Arte feita no Lilifunnels:** o resultado de `renderizar_arte` já abre a prévia e devolve o `previaId`.
- **Arte feita fora** (renderizada no computador, Canva, foto ou vídeo prontos): envie os arquivos com `preparar_upload_midia` e abra a prévia com `previsualizar_post` (`tipo`, as `urlPublica` na ordem e a `legenda` final). Vale também para mídias de `listar_midias`.
- Se a prévia não aparecer na tela, mostre as imagens pela `urlPublica` com o componente de prévia da skill `painel-visual` e use o mesmo `previaId`.

Peça a aprovação de: a arte final, a legenda e o horário (agora ou data e hora no fuso da conta). Pela prévia, o usuário pode pedir ajuste de arte, editar a legenda, agendar ou aprovar; os botões mandam a resposta no chat. **Mudou a legenda ou alguma imagem? Abra a prévia de novo** e use o `previaId` novo.

## 5. Publicar ou agendar
Só depois do "sim" explícito para aquela arte, legenda e horário:
- `publicar_instagram` com `tipo` (IMAGE, CAROUSEL ou REELS), as `urlPublica` na ordem, a `legenda` exatamente como na prévia, o `previaId` da prévia aprovada, `agendarPara` se for agendado e `confirmadoPeloUsuario=true`.
- Carrossel: 2 a 10 itens, imagens em JPEG, todas na mesma proporção do primeiro slide.
- Reels de teste: com `reelDeTeste`, o Reel aparece primeiro só para quem não segue a conta. `MANUAL` deixa o usuário decidir no app se compartilha com os seguidores; `AUTOMATICO` deixa o Instagram compartilhar se o Reel performar bem. Ofereça quando o usuário quiser testar um gancho ou tema sem expor os seguidores; só vale para REELS.
- Vários posts: cada um é um agendamento próprio (uma prévia e um `publicar_instagram` por post, cada um com seu `previaId` e seu `agendarPara`). Mostre o calendário completo, abra a prévia de cada post, peça a aprovação de cada um e agende um por um.
- Se o post tiver CTA de palavra-chave, depois de agendar crie a automação ligada a ele (skill `automacao-comentarios`, com o `id` da publicação em `publicacoesAgendadas`).
- Confira em `listar_publicacoes`. `UNKNOWN` ou `PUBLISHING`: não publique de novo.

Vídeo ou imagem do próprio usuário que não está na biblioteca: `preparar_upload_midia` devolve o endereço de envio e a `urlPublica`; depois, `previsualizar_post` com essas urls antes de publicar.

## Revisão final (antes de mostrar)
- A capa passa no teste dos 2 segundos?
- Tem pessoa ou prova real na arte?
- Cores e fontes batem com a marca?
- Um único CTA, sem promessa que o produto não cumpre e sem número inventado?
