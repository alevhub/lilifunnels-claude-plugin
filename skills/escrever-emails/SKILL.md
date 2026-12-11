---
name: escrever-emails
description: "Escreve e-mails de marketing no estilo que a pessoa escolher (tom, formato, tamanho do assunto, avulso ou sequência), com cuidado para não cair na aba Promoções. Use quando pedirem para escrever, reescrever ou melhorar e-mails, assuntos ou uma sequência antes de enviar pelo Lilifunnels."
---

# Lilifunnels · Escrever e-mails

Esta skill escreve. Criar templates, testar e agendar é com a skill `campanhas-email`. Fale sem jargão técnico.

## 1. Pergunte o estilo antes de escrever
Antes de perguntar, chame `obter_memoria_negocio`: `comunicacao` (tom, tratamento, assinatura), `personas`, `produtos` e a seção `guia-email` já podem responder boa parte. Se a pessoa ainda não disse, pergunte de uma vez o que faltar (uma pergunta por item, com opções clicáveis quando houver essa ferramenta). Pule o que ela já respondeu ou o que estiver salvo.

1. **Objetivo**: vender uma oferta · nutrir e criar confiança · avisar uma novidade · reativar quem sumiu.
2. **Tom**:
   - *Conversa de café*: primeira pessoa, como quem conta algo para um conhecido na mesa do café. Parágrafos corridos de 2 a 4 frases, uma ideia puxando a outra (nada de frases soltas, uma por linha). Uma cena do dia a dia ou uma história por e-mail, perguntas no meio do texto e um pedido de resposta no fim. Sem lista de benefícios, sem preço riscado e sem negrito de oferta. O preço aparece no máximo uma vez, só nos e-mails de prazo ("até quinta ele fica em 12x de R$ 97,70"). Assinatura só com o primeiro nome.
     Exemplo: "Sabe aquela sensação de chegar em casa sem energia nenhuma e pensar 'hoje não dá para estudar'? Eu entendo. E é justamente por isso que quero te mostrar uma história."
   - *Profissional direto*: claro e objetivo, sem gírias, benefícios em poucas linhas.
   - *Animado*: energia alta, frases de impacto, exclamações com moderação.
   - *Especialista*: explica um ponto com profundidade e chega na oferta como consequência.
3. **Formato**:
   - *Carta*: só texto, um link no meio da frase, sem botão, sem preço riscado. Melhor chance de cair na caixa Principal.
   - *Destaques*: botão, preço em negrito, preço antigo riscado, lista curta de benefícios. Mais chance de ir para Promoções.
   - *Misto*: carta nos e-mails de história e de dúvida, destaques nos de oferta e prazo.
4. **Assunto**: curto (2–5 palavras) · médio (6–9) · longo e descritivo (10+).
5. **Envio**: e-mail avulso ou sequência (quantos e até quando).
6. **Caixa de entrada**: priorizar a Principal (aceita menos elementos de venda) ou aceitar Promoções (pode ter botão e preço em destaque).

Ao final, ofereça gravar as escolhas na memória do negócio (`salvar_memoria_negocio`: `comunicacao` e, para formato e regras, a seção `guia-email`), para as próximas vezes. Só grave se a pessoa disser que sim.

Antes de mostrar, releia cada e-mail em voz alta: se parecer anúncio ou lista de frases, reescreva em parágrafos.
Frases que falam pela pessoa ("dezembro sempre me deixa pensativa") são sugestão: avise que ela pode trocar por uma história real dela.

## 2. Junte os fatos antes de escrever
- Preço, parcelamento, prazo, bônus, garantia: da página de venda ou da pessoa. Se a página não bater com o que ela disse, pergunte qual vale.
- Depoimentos e histórias só com fonte real (vídeo, print, texto). Se só tiver o título de um vídeo, use só o que o título diz e não invente nome, cargo ou tempo.
- Nunca prometa resultado que a pessoa não pode comprovar.

## 3. Assuntos
- Sempre 2 ou 3 opções no tamanho escolhido, com a recomendada primeiro e o motivo em uma frase.
- **Curto**: curiosidade ou prazo ("Isso aqui sobe em janeiro", "Faltam 3 dias", "O que vai rolar em dezembro").
- **Médio**: promessa clara ("O jeito de estudar com só 2 horas por dia").
- **Longo**: contexto completo, bom para nutrição e conteúdo ("Como ele saiu de 14 horas por dia para o home office como programador").
- A primeira linha do e-mail precisa responder à curiosidade do assunto. Assunto que promete e não entrega gasta a confiança para os próximos e-mails.
- Evite no assunto: CAIXA ALTA, "grátis", "promoção", "desconto", "R$", muitos emojis e "!!!".
- Se houver várias listas, ofereça testar dois assuntos (um em metade das listas e o outro na outra metade) e comparar a abertura depois, com `metricas_campanhas`.

## 4. Como o e-mail sai no Lilifunnels
- Cada linha do texto vira um parágrafo, dentro do layout da conta (logo, rodapé, descadastro). Não monte layout próprio.
- Dá para usar `<strong>`, `<s>` e links. Botão é um link com estilo: `<a href="URL" style="display:inline-block;background:#673de6;color:#ffffff;padding:14px 22px;border-radius:6px;font-weight:bold;text-decoration:none">Texto</a>`. No formato *carta*, use só link no texto: `<a href="URL">dá uma olhada aqui</a>`.
- Nome do contato: `{{nome}}`. Confira no e-mail de teste se o nome aparece. Se chegar "{{nome}}" escrito, troque a saudação por "Oi!".
- Resposta de formulário: `{{resposta.<id do campo>}}` traz o que a pessoa respondeu (opções saem com o rótulo), inclusive de quem começou e não terminou. Use só em fluxos de listas de formulário, onde a resposta existe; sem resposta, o trecho fica vazio.
- Todo link leva UTM própria por e-mail (`utm_content=e1`, `e2`…).

## 5. Para fugir da aba Promoções
Diga com honestidade: nada garante a caixa Principal. O Gmail decide pelo conteúdo, pelo remetente e por como cada pessoa interage. O que ajuda:
- **Pedir resposta** ("me responde com um EU QUERO", "me conta qual é sua maior dúvida"). As respostas ensinam ao Gmail que é conversa. É a alavanca mais forte.
- Um link só, no meio do texto. Sem botão, sem preço riscado, poucos números em R$.
- Texto curto, como de pessoa para pessoa, e remetente com nome de pessoa ("Ana | Marca"), com uma caixa de resposta que alguém lê.
- E-mail de oferta e de último dia normalmente vai para Promoções mesmo. Tudo bem: complemente o último dia com WhatsApp, se a conta tiver.

Para cada e-mail, informe a **chance de cair na Principal** (alta, média ou baixa) com o motivo em poucas palavras.

## 6. Sequências
Monte primeiro uma tabela: data, horário, objetivo do e-mail, assunto e formato. Depois escreva os e-mails.
- **Oferta com prazo**: abertura (o que é e até quando) → história de aluno ou cliente → dúvida mais comum respondida → segunda história ou presente → faltam X dias → último dia.
- **Nutrição**: 3–5 e-mails de conteúdo útil, um por semana, e uma oferta leve no final.
- **Reativação**: "sentimos sua falta" com pergunta → conteúdo de valor → oferta simples → "vou parar de te mandar e-mails?" (a pessoa responde se quiser continuar).
- Espace pelo menos 2 dias entre e-mails, menos na última semana do prazo. Evite feriados (24–25/12, 31/12 à noite) a menos que a pessoa queira.
- Varie o horário entre os e-mails (manhã, almoço, noite) para descobrir com as métricas qual funciona com a lista.

## 7. Entregue e passe adiante
Antes de oferecer o agendamento, lembre que a conta precisa de domínio de envio verificado (seção 0 da skill `campanhas-email`).
Mostre a tabela da sequência e cada e-mail: assunto (com as alternativas), texto e chance de Principal. Ajuste até a pessoa aprovar. Depois, siga a skill `campanhas-email`: criar os templates, testar na lista de testes, agendar e conferir.
