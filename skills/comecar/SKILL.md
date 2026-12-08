---
name: comecar
description: Boas-vindas do Lilifunnels: mostra o cardápio do que dá para fazer (funil de e-mail, campanhas, resultados dos e-mails, listas e leads, automações do Instagram, Instagram, YouTube e TikTok) com o que a conta já tem configurado, e pergunta por onde começar. Use quando a pessoa acabou de conectar o Lilifunnels, cumprimenta sem pedido ("oi", "e agora?"), ou pergunta o que dá para fazer, como começar ou para que serve.
---

# Lilifunnels · Começar

Quem conecta o Lilifunnels costuma lembrar só do Instagram. Mostre que dá para fazer muito mais e deixe a pessoa escolher.

## 1. Olhe a conta (sem perguntar)
Chame juntas, só leitura:
- `perfil_instagram`: Instagram conectado e qual @;
- `status_dominio_email`: se a conta já pode enviar e-mail (`prontoParaEnviar`);
- `listar_listas`: quantas listas existem;
- `listar_automacoes`: quantas automações e campanhas, e quantas ativas;
- `resumo_leads`: quantos leads.

Se alguma falhar, siga sem ela; não trave a boas-vindas.

## 2. Mostre o cardápio
Uma linha de abertura e o cardápio em lista curta, cada item com um exemplo de pedido. Marque o que a conta já tem e o que falta:

1. **Funil de e-mail**: lista de entrada, sequência de e-mails e automação que envia sozinha. "Monta um funil de boas-vindas para quem entrar na lista X." (skill `campanhas-email`)
2. **Campanha de e-mail**: um e-mail para uma ou mais listas, com teste antes e agendamento. "Manda a promoção de sexta para a lista de clientes." (skill `campanhas-email` e `escrever-emails`)
3. **Resultados dos e-mails**: enviados, entregues, aberturas e cliques. "Como foram meus e-mails este mês?" (`metricas_campanhas`)
4. **Listas e leads**: criar listas, ver quantos contatos e de onde vieram. "Quantos leads entraram esta semana?"
5. **Automação de comentário no Instagram**: quem comentar a palavra recebe o material no Direct e pode deixar o e-mail. "Quem comentar GUIA recebe o link." (skill `automacao-comentarios`)
6. **Instagram**: diagnóstico, ideias, carrossel e publicação ou agendamento. "Faz um diagnóstico do meu perfil." (skills `diagnostico-instagram` e `criar-post`)
7. **YouTube e TikTok**: métricas, público e comentários dos canais conectados.

Ajuste ao que a conta tem:
- **Sem domínio de e-mail pronto**: nos itens 1 e 2, diga que o envio de e-mail precisa do domínio configurado e mostre `linkConfiguracao` (ou https://www.lilifunnels.com/settings/domains). Listas e automações já podem ser montadas.
- **Instagram não conectado**: no item 6, mostre o `linkConexao`. O resto funciona sem ele.
- **Conta nova** (sem listas nem automações): sugira começar pelo funil de e-mail ou pela automação de comentário, que juntos trazem e nutrem os leads.
- **Conta em uso**: sugira o próximo passo pelo que existe (por exemplo, lista com leads e sem automação → um funil de boas-vindas).

## 3. Pergunte por onde começar
Termine com uma pergunta só, já com a sugestão: "Por onde quer começar? Pelo que vi, eu iria no funil de boas-vindas para a lista X."

Depois da escolha, siga a skill da área. Nada é criado, enviado ou publicado sem um "sim" para aquela ação (skill `usar-lilifunnels`).

## Tom
Português do Brasil, frases curtas, sem jargão ("MCP", "API", "endpoint", "template HTML"). O cardápio cabe numa tela; não explique cada ferramenta.
