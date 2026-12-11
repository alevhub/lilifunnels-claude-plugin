---
name: comecar
description: "Boas-vindas do Lilifunnels: mostra o cardápio do que dá para fazer (funil de e-mail, campanhas, resultados dos e-mails, listas e leads, automações do Instagram, Instagram, YouTube, TikTok, memória do negócio e oportunidades) com o que a conta já tem configurado, e pergunta por onde começar. Use quando a pessoa acabou de conectar o Lilifunnels, cumprimenta sem pedido (\"oi\", \"e agora?\"), ou pergunta o que dá para fazer, como começar ou para que serve."
---

# Lilifunnels · Começar

Quem conecta o Lilifunnels costuma lembrar só do Instagram. Mostre que dá para fazer muito mais e deixe a pessoa escolher.

## 1. Olhe a conta (sem perguntar)
Chame juntas, só leitura:
- `perfil_instagram`: Instagram conectado e qual @;
- `status_dominio_email`: se a conta já pode enviar e-mail (`prontoParaEnviar`);
- `listar_listas`: quantas listas existem;
- `resumo_automacoes`: quantas automações e campanhas, e quantas ativas (se não existir, `listar_automacoes`);
- `listar_formularios`: quantos formulários e quantos envios;
- `resumo_leads`: quantos leads;
- `obter_memoria_negocio`: se a empresa já ensinou o negócio ao Lilifunnels;
- `oportunidades`: o que a conta já indica fazer agora.

Se alguma falhar, siga sem ela; não trave a boas-vindas.

## 2. Mostre o cardápio
Uma linha de abertura e o cardápio em lista curta, cada item com um exemplo de pedido. Marque o que a conta já tem e o que falta:

1. **Funil de e-mail**: lista de entrada, sequência de e-mails e automação que envia sozinha, com espera, "abriu ou não abriu", "clicou ou não clicou", troca de lista e tags. "Monta um funil de boas-vindas para quem entrar na lista X." (skill `campanhas-email`)
2. **Formulário de captura**: uma tela ou em etapas, com caminhos por resposta; quem responde entra na lista e o funil começa ao concluir, separando quem começou de quem terminou. "Cria um formulário de inscrição para o meu webinar." (skill `formularios`)
3. **Campanha de e-mail**: um e-mail para uma ou mais listas, com teste antes e agendamento. "Manda a promoção de sexta para a lista de clientes." (skill `campanhas-email` e `escrever-emails`)
4. **Resultados dos e-mails**: enviados, entregues, aberturas e cliques. "Como foram meus e-mails este mês?" (`metricas_campanhas`)
5. **Listas, tags e leads**: criar listas, ver as tags, quantos contatos e de onde vieram. "Quantos leads entraram esta semana?"
6. **Automação de comentário no Instagram**: quem comentar a palavra recebe o material no Direct e pode deixar o e-mail. "Quem comentar GUIA recebe o link." (skill `automacao-comentarios`)
7. **Instagram**: diagnóstico, ideias, carrossel e publicação ou agendamento. "Faz um diagnóstico do meu perfil." (skills `diagnostico-instagram` e `criar-post`)
8. **YouTube e TikTok**: métricas, público e comentários dos canais conectados.
9. **Memória do negócio**: ensinar uma vez o que a empresa vende, para quem, o tom e a marca; toda estratégia e todo e-mail passam a partir dela. "Quero ensinar o meu negócio para você." (`obter_memoria_negocio`, `salvar_memoria_negocio`)
10. **Leads prontos para comprar e oportunidades**: quentes, mornos e frios com o motivo, e o que fazer agora com os dados da conta. "Quem está pronto para comprar?" "O que eu faço esta semana?" (`leads_por_nivel`, `oportunidades`)

Ajuste ao que a conta tem:
- **Sem domínio de e-mail pronto**: nos itens 1 e 3, diga que o envio de e-mail precisa do domínio configurado e mostre `linkConfiguracao` (ou https://www.lilifunnels.com/settings/domains). Listas e automações já podem ser montadas.
- **Instagram não conectado**: no item 7, mostre o `linkConexao`. O resto funciona sem ele.
- **Conta nova** (sem listas nem automações): sugira começar pelo funil de e-mail com um formulário ou com a automação de comentário, que trazem os leads e já começam a nutri-los.
- **Sem memória do negócio** (`obter_memoria_negocio` com `existe=false`): no item 9, diga que leva poucos minutos e que as próximas conversas já começam sabendo do negócio.
- **Com oportunidades** (`oportunidades` com itens de prioridade alta): cite a primeira como sugestão de começo.
- **Conta em uso**: sugira o próximo passo pelo que existe (por exemplo, lista com leads e sem automação → um funil de boas-vindas).

## 3. Pergunte por onde começar
Termine com uma pergunta só, já com a sugestão: "Por onde quer começar? Pelo que vi, eu iria no funil de boas-vindas para a lista X."

Depois da escolha, siga a skill da área. Nada é criado, enviado ou publicado sem um "sim" para aquela ação (skill `usar-lilifunnels`).

## Tom
Português do Brasil, frases curtas, sem jargão ("MCP", "API", "endpoint", "template HTML"). O cardápio cabe numa tela; não explique cada ferramenta.
