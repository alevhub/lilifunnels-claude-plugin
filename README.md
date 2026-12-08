# Lilifunnels

Conecte o Lilifunnels ao Claude e monte o seu funil conversando: listas, funis e campanhas de e-mail, resultados dos e-mails, automações que transformam comentários do Instagram em leads, e o Instagram em si (diagnóstico, posts na sua identidade visual, publicação e agendamento).

## O que você pode pedir
- "O que dá para fazer?" — o cardápio completo, com o que a sua conta já tem configurado e por onde começar.
- "Monta um funil de boas-vindas para quem entrar na lista" — lista, sequência de e-mails e automação que envia sozinha.
- "Como foram meus e-mails este mês?" — enviados, entregues, aberturas e cliques de cada campanha e automação.
- "Cria uma lista para os inscritos do webinar" — listas e leads organizados.
- "Faça um diagnóstico do meu Instagram" — métricas, melhores posts, público e o que fazer nas próximas semanas.
- "Me dá ideias de posts para este mês" e "Cria um carrossel sobre..." — com texto escrito para o seu público e arte pronta, mostrada numa prévia do post antes de qualquer publicação.
- "Agenda esse post para sexta às 18h" — publicação e agendamento no Instagram (inclusive vários posts e Reels de teste), sempre com a sua aprovação.
- "Quem comentar GUIA no post de sexta recebe o material" — automação pronta antes do post sair, ligada a ele quando for publicado.
- "Quem comentar IA recebe o link no Direct" — automação de comentário com resposta pública, Direct e captura de e-mail.
- "Manda um e-mail da promoção para minhas listas" — campanha ou sequência de e-mail com teste antes, agendamento, conferência, correção de horário e resultado (aberturas e cliques).
- "Como estão meus leads?" e "Quanto falta do meu teste?" — leads, listas e situação da assinatura.

## Skills incluídas
- **comecar**: boas-vindas com o cardápio do que dá para fazer e o que a conta já tem configurado.
- **usar-lilifunnels**: qual ferramenta usar para cada pedido, regras de métricas e confirmações.
- **diagnostico-instagram**: diagnóstico do perfil com números da própria conta e ações para as próximas semanas.
- **criar-post**: texto, arte na identidade da marca, prévia, aprovação e publicação ou agendamento.
- **automacao-comentarios**: comentário com palavra-chave → resposta pública → Direct → captura do lead.
- **escrever-emails**: e-mails e sequências no tom e formato que você escolher (conversa de café, direto, animado ou especialista), com assuntos curtos ou longos e dicas para fugir da aba Promoções.
- **campanhas-email**: campanhas e sequências de e-mail, do texto ao resultado, inclusive e-mails para leads vindos do Instagram.
- **painel-visual**: resultados em painéis com a marca Lilifunnels e as fotos reais dos posts.

## Instalar

No Claude Code:

```
/plugin marketplace add alevhouse/lilifunnels-claude-plugin
/plugin install lilifunnels@lilifunnels
```

No Claude (web e desktop): Customize > Plugins > adicionar marketplace `alevhouse/lilifunnels-claude-plugin`.

## Como começar
1. Crie sua conta em https://www.lilifunnels.com e conecte o Instagram profissional.
2. Instale o plugin e conecte o conector **Lilifunnels**: você faz login no Lilifunnels e escolhe a empresa.
3. Pergunte ao Claude "o que dá para fazer?" ou escolha um dos atalhos do Lilifunnels no menu do chat (Começar, Montar um funil de e-mail, Ver os resultados dos e-mails e outros).

Nada é publicado, respondido ou automatizado sem a sua confirmação no chat.

## Dados
O plugin acessa, pelo conector `api.lilifunnels.com`, os dados da conta Lilifunnels que você autorizar: métricas e posts do Instagram conectado, comentários, leads, listas, automações e mídias. Imagens geradas para posts ficam temporariamente no armazenamento do Lilifunnels para a publicação. O plugin não guarda dados por conta própria. 
- Política de privacidade: https://www.lilifunnels.com/privacy-policy
- Termos de uso: https://www.lilifunnels.com/terms
