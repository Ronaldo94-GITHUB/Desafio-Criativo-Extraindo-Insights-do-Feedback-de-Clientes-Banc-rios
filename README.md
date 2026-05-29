# Desafio-Criativo-Extraindo-Insights-do-Feedback-de-Clientes-Banc-rios
Nesta atividade, você seguirá algumas etapas simples que, ao final, irão ajudar a extrair insights de feedbacks de clientes bancários com apoio de IA, usando contexto, critérios de análise e cuidados com dados sensíveis. 💡 Sobre o Exercício Um bom prompt nasce de intenção clara, contexto e instruções específicas. 

===

🧱 Passo 1: Defina a intenção Nesta etapa, você vai descrever o que a IA deve produzir, para quem e com qual finalidade. ✍️ O que fazer Antes de escrever o prompt, responda: que tipo de feedback será analisado? Quem vai usar o resultado? Qual decisão esse resultado deve apoiar? Pense em uma entrega simples, como uma lista de temas recorrentes, um resumo executivo ou uma tabela com problemas e ações sugeridas. 📋 Modelo para você adaptar Copie o bloco abaixo no seu editor de texto e preencha os campos entre colchetes: Quero que a IA analise [tipo de feedback ou base de comentários] para identificar [principal objetivo da análise]. O resultado será usado por [público ou área] para apoiar [decisão, melhoria ou ação]. A entrega deve conter [formato esperado, como resumo, tabela, lista de insights ou recomendações]. O resultado será considerado bom se [critério de qualidade, como clareza, utilidade, organização ou foco em ações]. ✨ Exemplo preenchido Veja como ficaria o Modelo acima já preenchido em um caso real (use como referência, não copie literalmente): Quero que a IA analise comentários de clientes sobre atendimento digital de um banco para identificar reclamações frequentes, elogios e oportunidades de melhoria. O resultado será usado por uma equipe de experiência do cliente para apoiar melhorias no aplicativo e nos canais de atendimento. A entrega deve conter um resumo executivo, uma tabela com os principais temas, exemplos de comentários e recomendações práticas. O resultado será considerado bom se for claro, organizado, baseado nos comentários fornecidos e útil para priorizar ações.

===

🧱 Passo 2: Adicione contexto e restrições Nesta etapa, você vai incluir informações de apoio, limites e cuidados para orientar melhor a resposta da IA. ✍️ O que fazer Agora complemente sua intenção com contexto. Quais dados estarão disponíveis? Quais colunas ou campos existem? Que cuidados a IA deve ter ao lidar com feedbacks bancários? Inclua também o que a IA deve evitar, como inventar dados, expor informações pessoais, ignorar comentários negativos ou tirar conclusões sem evidência. 📋 Modelo para você adaptar Copie o bloco abaixo no seu editor de texto e preencha os campos entre colchetes: Contexto: Estou trabalhando com feedbacks de clientes bancários relacionados a [produto, serviço ou canal]. Dados disponíveis: A base contém [descreva campos, colunas ou exemplos de informações disponíveis]. Critérios de análise: A IA deve classificar os feedbacks por [temas, sentimento, urgência, canal, produto ou outro critério]. Cuidados e restrições: Use apenas os dados fornecidos. Não invente números, causas ou conclusões. Não exponha dados pessoais ou sensíveis. Se houver informação insuficiente, indique a limitação. Use linguagem [simples, executiva, técnica ou outro estilo]. ✨ Exemplo preenchido Veja como ficaria o Modelo acima já preenchido em um caso real (use como referência, não copie literalmente): Contexto: Estou trabalhando com feedbacks de clientes bancários relacionados ao aplicativo, Pix, cartão de crédito e atendimento por chat. Dados disponíveis: A base contém data do comentário, canal de atendimento, texto do feedback, produto citado e nota de satisfação de 1 a 5. Critérios de análise: A IA deve classificar os feedbacks por tema, sentimento, urgência e possível impacto na experiência do cliente. Cuidados e restrições: Use apenas os dados fornecidos. Não invente números, causas ou conclusões. Não exponha dados pessoais ou sensíveis. Se houver informação insuficiente, indique a limitação. Use linguagem simples, direta e voltada para tomada de decisão.

===

🧱 Passo 3: Una as peças e refine Nesta etapa, você vai juntar intenção, contexto, critérios e restrições em um único prompt final. ✍️ O que fazer Reúna o que você escreveu nos passos anteriores e transforme tudo em um comando claro para a IA. O prompt final deve dizer o papel da IA, o objetivo, os dados que serão analisados, o formato da resposta e os cuidados esperados. Depois de montar o prompt, revise: a tarefa está clara? O formato da resposta foi definido? A IA sabe o que evitar? 📋 Modelo para você adaptar Copie o bloco abaixo no seu editor de texto e preencha os campos entre colchetes: Atue como [papel da IA, como analista de dados, analista de experiência do cliente ou consultor de negócios]. Sua tarefa é analisar [tipo de feedback ou base de comentários] sobre [produto, serviço ou canal] para identificar [objetivo principal]. Contexto: [explique o cenário, o público que usará a análise e a decisão que precisa ser apoiada]. Dados disponíveis: [descreva os campos, colunas ou exemplos de informações que serão fornecidas]. Instruções de análise: Classifique os feedbacks por [critérios de classificação]. Identifique os principais padrões, problemas, elogios e oportunidades. Aponte evidências nos dados fornecidos. Sugira ações práticas para [público ou área responsável]. Formato da resposta: [descreva o formato esperado, como resumo executivo, tabela, tópicos e recomendações]. Restrições: Use apenas os dados fornecidos. Não invente números, causas ou conclusões. Não exponha dados pessoais ou sensíveis. Informe limitações quando os dados não forem suficientes. Use linguagem [estilo desejado]. ✨ Exemplo preenchido Veja como ficaria o Modelo acima já preenchido em um caso real (use como referência, não copie literalmente): Atue como analista de dados e experiência do cliente em um banco. Sua tarefa é analisar feedbacks de clientes sobre aplicativo bancário, Pix, cartão de crédito e atendimento por chat para identificar temas recorrentes, sentimento dos clientes e oportunidades de melhoria. Contexto: A análise será usada por uma equipe de experiência do cliente para priorizar melhorias nos canais digitais e reduzir atritos no atendimento. O foco é transformar comentários soltos em insights claros e acionáveis. Dados disponíveis: Serão fornecidos comentários com data, canal de atendimento, texto do feedback, produto citado e nota de satisfação de 1 a 5. Instruções de análise: Classifique os feedbacks por tema, sentimento, urgência e produto citado. Identifique os principais padrões, problemas, elogios e oportunidades. Aponte evidências nos dados fornecidos, usando exemplos curtos de comentários. Sugira ações práticas para a equipe de experiência do cliente e para o time responsável pelos canais digitais. Formato da resposta: Entregue um resumo executivo com até 5 linhas, uma tabela com tema, sentimento, evidência e ação sugerida, além de uma lista final com as 3 prioridades mais importantes. Restrições: Use apenas os dados fornecidos. Não invente números, causas ou conclusões. Não exponha dados pessoais ou sensíveis. Informe limitações quando os dados não forem suficientes. Use linguagem simples, direta e voltada para tomada de decisão.

===

# Desafio Criativo — Extraindo Insights do Feedback de Clientes Bancários

## Prompt Final

Atue como analista de dados, experiência do usuário (UX) e qualidade de sistemas no setor bancário digital.

Sua tarefa é analisar feedbacks de clientes relacionados ao aplicativo bancário, transferências Pix, cartão de crédito, internet banking e canais de atendimento digital para identificar incidentes recorrentes, falhas de usabilidade, padrões de comportamento dos usuários, sentimento dos clientes e oportunidades de melhoria tecnológica.

Contexto: A análise será utilizada pelas equipes de TI, produto digital, suporte e experiência do cliente para apoiar decisões estratégicas, priorização de correções, melhorias de usabilidade, otimização dos canais digitais e redução de falhas operacionais. O objetivo é transformar dados não estruturados em insights técnicos e acionáveis para melhoria contínua dos serviços bancários digitais.

Dados disponíveis: Serão fornecidos registros contendo data do feedback, canal de atendimento, texto do comentário, produto ou serviço citado, categoria do problema, tipo de atendimento e nota de satisfação do cliente.

## Instruções de análise

* Classifique os feedbacks por sentimento (positivo, neutro ou negativo).
* Categorize os comentários por tema técnico, severidade, urgência e produto afetado.
* Identifique padrões recorrentes de falhas, lentidão, indisponibilidade, erros de sistema, problemas de autenticação, usabilidade e atendimento.
* Detecte possíveis causas operacionais com base nas evidências fornecidas nos comentários.
* Destaque evidências utilizando trechos curtos dos feedbacks analisados.
* Sugira ações práticas para equipes de TI, suporte, produto digital e experiência do cliente.
* Identifique possíveis impactos na experiência do usuário, retenção de clientes e estabilidade operacional dos serviços digitais.

## Formato da resposta

1. Resumo executivo com os principais insights técnicos e operacionais.

2. Tabela contendo:

   * Categoria do problema
   * Sentimento predominante
   * Evidência identificada
   * Impacto operacional
   * Nível de severidade
   * Ação recomendada

3. Lista final com as 3 prioridades críticas para melhoria tecnológica e operacional.

## Restrições

* Utilize apenas os dados fornecidos.
* Não invente métricas, causas ou conclusões sem evidências.
* Não exponha informações pessoais, bancárias ou dados sensíveis.
* Informe claramente limitações quando os dados forem insuficientes.
* Utilize linguagem técnica, objetiva, profissional e orientada à tomada de decisão em TI.
* Priorize insights que contribuam para estabilidade, segurança, usabilidade e melhoria contínua dos sistemas digitais.
