---
name: diagnostico-instagram
description: "Diagnóstico do Instagram com o Lilifunnels: o que está funcionando, o que não está, melhores e piores posts, público e as ações das próximas semanas. Use quando o usuário pedir análise, checkup ou diagnóstico do perfil, ou perguntar como estão os posts."
---

# Lilifunnels · Diagnóstico do Instagram

Entrega um diagnóstico curto, com números da própria conta, que termina em ações concretas. Use as regras da skill `usar-lilifunnels`.

## 1. Coletar
1. `perfil_instagram`: confirme a conta.
2. `metricas_posts_periodo` dos últimos 90 dias (em janelas de até 50 posts). Se o usuário pedir outro período, use o dele.
3. `insights_conta` dos últimos 30 dias.
4. `publico_conta` (contas com 100+ seguidores).
5. Opcional: `comentarios_post` dos 3 posts com mais comentários, para saber o que o público pergunta.

Salve os posts num CSV e faça as contas em Python.

## 2. Calcular por post
- **Envios por alcance** = compartilhamentos ÷ alcance (chega a quem não segue).
- **Salvamentos por alcance** = salvamentos ÷ alcance (valor percebido; principal sinal de carrossel).
- **Engajamento por alcance** = (curtidas + comentários + salvamentos + compartilhamentos) ÷ alcance.
- **Reels:** taxa de pulo (qualidade do gancho) e tempo médio assistido ÷ duração (qualidade do meio).
- **Índice de outlier** = métrica do post ÷ mediana do mesmo formato. ≥ 2 é destaque positivo; ≤ 0,5, negativo.

Higiene: tire das medianas os posts com menos de 2 dias. Formato com menos de 5 posts: escreva "amostra pequena" em vez de calcular outlier.

## 3. Ler
- **Formato:** qual traz alcance (descoberta) e qual traz salvamento e seguidor.
- **Tema:** agrupe os posts por assunto e compare as medianas.
- **Top 3 e bottom 3** pelo índice de outlier: gancho ou capa, tema, formato, horário. Procure o padrão, não a exceção.
- **Funil:** alcance → visitas ao perfil → seguidores. Muito alcance com pouco seguidor costuma ser bio fraca ou conteúdo desconectado do que o perfil promete.
- **Horário:** só com 3+ posts por faixa; senão, use os horários online de `publico_conta`.

## 4. Entregar
Cinco blocos, nesta ordem:
1. **O que está funcionando**, com o número.
2. **O que não está**, com o número.
3. **Por quê**: hipóteses ligadas a uma evidência. Sem evidência, escreva "hipótese".
4. **Próximas 4 semanas**: 3 a 5 ações priorizadas, cada uma com o que fazer e como medir.
5. **O que testar**: 1 ou 2 testes simples (ex.: mesmo tema em Reels e em carrossel).

Mostre no painel de desempenho da skill `painel-visual` e, no texto, só a conclusão e a primeira ação. Com menos de 10 posts no período, diga claramente que a amostra é pequena.

## Não fazer
- Inventar benchmark do nicho ou "taxa média do Instagram".
- Tratar métrica ausente como zero.
- Recomendar algo genérico ("poste com frequência") sem ligar a um número da conta.
