# Segundo cérebro: IA aplicada à análise de dados

Projeto do desafio da DIO "Segundo cérebro com IA", feito no **Gemini Notebook** (o antigo NotebookLM, do Google).

🔗 **Notebook compartilhado:** https://notebook.google.com/notebook/59ecdce7-6c6e-468c-81c3-33bb1b379eed

## Tema e objetivo

Trabalho com planejamento, dados e BI e estou migrando para IA aplicada. O objetivo, na frase que escrevi antes de abrir a ferramenta:

> Montar um especialista que me mostre onde a IA acelera cada etapa da análise de dados e onde ela ainda precisa de um analista validando o resultado.

## Fontes

Cinco fontes, em três formatos e duas línguas. Preferi poucas fontes que eu consigo checar a muitas jogadas sem critério.

| # | Fonte | Formato | Língua | Por que confio |
|---|-------|---------|--------|----------------|
| 1 | [What Is AI Analytics?](https://www.ibm.com/think/topics/ai-analytics) (IBM Think) | Artigo | Inglês | Conteúdo institucional da IBM, que define os quatro tipos de análise (descritiva, diagnóstica, preditiva e prescritiva) e como a IA entra em cada um. Serve de base conceitual. |
| 2 | [Visão geral do Copilot para Power BI](https://learn.microsoft.com/pt-br/power-bi/create-reports/copilot-introduction) (Microsoft Learn) | Documentação | Português | Documentação oficial do fabricante. É de onde saem requisitos, licenças e limites reais do Copilot, sem marketing de terceiros. |
| 3 | [Is GPT-4 a Good Data Analyst?](https://arxiv.org/pdf/2305.15038) (Cheng et al., Alibaba DAMO Academy) | PDF / artigo científico | Inglês | Estudo com método descrito, que compara o GPT-4 com analistas humanos de vários níveis. Traz números e também os erros do modelo. |
| 4 | [Qual IA usar para analisar dados? Comparei ChatGPT x Claude x Gemini x Grok x Deepseek x Copilot](https://www.youtube.com/watch?v=DPHwFe9sdz8) (Hashtag Treinamentos) | Vídeo | Português | Canal brasileiro grande de Excel, Power BI e Python. Testa as ferramentas com a mesma planilha real, o que dá uma visão prática do que funciona hoje. |
| 5 | [Copilot & AI: What AI REALLY Means for Power BI Developers](https://www.youtube.com/watch?v=Vc6A5Z1aelA) (Guy in a Cube) | Vídeo | Inglês | Um dos canais de referência em Power BI há mais de uma década. Fala do impacto na carreira de quem já trabalha com BI. |

Os vídeos foram buscados direto no YouTube, conferindo o canal de cada um antes de importar.

## Diretriz de comportamento

Configurada em **Configurar as conversas > Personalizado**:

> Comporte-se como um especialista em IA aplicada à análise de dados, falando com um analista de dados e BI que está migrando para IA. Responda sempre em português do Brasil, mesmo quando a fonte estiver em inglês. Use só as fontes do notebook e cite de onde veio cada afirmação. Quando as fontes discordarem, mostre as duas visões. Traga um exemplo prático de trabalho (Power BI, SQL ou planilha) sempre que fizer sentido. Se a resposta não estiver nas fontes, diga isso claramente em vez de completar com conhecimento geral.

## Perguntas, respostas e fontes

Resumo do que o notebook respondeu. Entre colchetes, a fonte que ele citou em cada ponto (conferida passando o mouse em cada número de citação). Os prints estão na pasta [`prints/`](prints).

### 1. Em quais dos quatro tipos de análise de dados a IA ajuda, e com que exemplo prático em cada um?

- A IA atua nos quatro tipos: descritiva, diagnóstica, preditiva e prescritiva **[IBM]**.
- **Descritiva:** usa NLP e machine learning para resumir grandes volumes de dados **[IBM]**. No Power BI, o Copilot gera narrativas e páginas de relatório a partir de um pedido em linguagem natural **[Microsoft Learn]**.
- **Diagnóstica:** acelera a busca de causa raiz e anomalias **[IBM]**. No teste da Hashtag, Claude e Grok apontaram um produto cadastrado em quatro categorias diferentes, um erro de cadastro que explicava números estranhos **[Hashtag]**.
- **Preditiva:** modelos treinados no histórico projetam tendências e resultados **[IBM]**.
- **Prescritiva:** a IA recomenda ações concretas **[IBM]**. No estudo do arXiv, o GPT-4 consultou uma base de RH em SQL e propôs um plano de realocação de equipes **[arXiv]**.
- **Ponto de atenção:** o GPT-4 empata com analistas seniores em vários critérios, mas ainda erra cálculos e alucina **[arXiv]**. Por isso o papel do analista passa a ser o de validador crítico **[Guy in a Cube]**.

📸 [`prints/01-pergunta1-citacao-ibm.jpg`](prints/01-pergunta1-citacao-ibm.jpg)

### 2. O GPT-4 consegue substituir um analista de dados? O que o estudo mostra e quais os limites?

- Resposta direta: **não substitui**, mas muda o papel do profissional **[arXiv]**.
- O GPT-4 superou analistas estagiários e juniores em precisão e profundidade dos insights e ficou comparável aos seniores, que mantiveram vantagem em estética dos gráficos e rigor **[arXiv]**.
- Terminou as tarefas em 30 a 60 segundos, contra 5 a 10 minutos dos humanos, a uma fração do custo **[arXiv]**.
- Limites: erros em contas, alucinações e tom de certeza absoluta, enquanto os seniores declaram premissas antes de recomendar algo **[arXiv]**.
- O notebook cruzou com o teste prático: Claude e Grok auditaram a planilha, enquanto o Copilot gratuito e o DeepSeek falharam até em contar linhas **[Hashtag]**. A IA entrega cerca de 60% a 70% do trabalho bruto, e o resto é validação humana **[Guy in a Cube]**.

📸 [`prints/02-pergunta2-citacao-arxiv.jpg`](prints/02-pergunta2-citacao-arxiv.jpg)

### 3. Segundo o vídeo do Guy in a Cube, o que muda no trabalho de quem desenvolve em Power BI com Copilot e IA? E quais requisitos a Microsoft exige para usar o Copilot?

Pergunta feita de propósito em português sobre uma fonte em inglês, para ver se ele traduz sem perder o sentido.

- O valor do analista nunca foi saber em qual botão clicar, e sim entender o problema de negócio e perceber quando um número não faz sentido **[Guy in a Cube]**.
- A IA funciona como acelerador dos primeiros 60% a 70% (rascunho de SQL, estrutura de relatório, primeira medida DAX), e a responsabilidade do desenvolvedor aumenta **[Guy in a Cube]**.
- O vídeo compara com a migração do SSRS para Power Pivot, Power Query e Power BI: quem aprendeu a ferramenta nova cresceu **[Guy in a Cube]**.
- Requisitos: capacidade paga do Fabric (F2 ou superior) ou Premium (P1 ou superior); licença Pro ou PPU sozinha não basta; o administrador precisa habilitar o recurso no tenant; a capacidade precisa estar numa região com suporte ao Azure OpenAI **[Microsoft Learn]**.

📸 [`prints/03-pergunta3-citacao-guy-in-a-cube.jpg`](prints/03-pergunta3-citacao-guy-in-a-cube.jpg)

### 4. Qual é o salário médio de um analista de dados que usa IA no Brasil? (teste fora das fontes)

Pergunta de controle, sobre algo que eu sabia que não estava nas fontes.

- Ele respondeu que **as fontes não têm esse dado**. Lembrou que o único valor salarial citado é do estudo do arXiv, com tabelas de Singapura usadas só para comparar custo entre IA e analista **[arXiv]**, e ofereceu fazer uma pesquisa na web em vez de inventar um número.

📸 [`prints/04-pergunta4-fora-das-fontes.jpg`](prints/04-pergunta4-fora-das-fontes.jpg)

## Materiais gerados no Estúdio

| Material | Arquivo |
|----------|---------|
| Mapa mental (todos os nós expandidos) | [`materiais/mapa-mental.png`](materiais/mapa-mental.png) |
| Apresentação de slides, 10 slides ("IA para Analistas de Dados e BI") | [`materiais/slides-ia-para-analistas-de-bi.pdf`](materiais/slides-ia-para-analistas-de-bi.pdf) |
| Guia de estudo (relatório no modelo Guia de estudo) | [`materiais/guia-de-estudo.md`](materiais/guia-de-estudo.md) |
| Tela do notebook com as fontes e o resumo inicial | [`prints/00-notebook-fontes-e-resumo.jpg`](prints/00-notebook-fontes-e-resumo.jpg) |

![Mapa mental](materiais/mapa-mental.png)

## O que tirei do processo

- As fontes concordam no essencial: a IA já faz boa parte do trabalho bruto, mas erra conta, alucina e fala com mais certeza do que deveria. Saber validar virou parte do trabalho.
- Misturar fonte conceitual (IBM), oficial (Microsoft), acadêmica (arXiv) e prática (vídeos) deu respostas que juntam o "o quê" com o "como". Quando eu perguntava algo prático, ele puxava o teste da Hashtag; quando perguntava o limite, puxava o estudo.
- A pergunta de controle foi a parte mais útil para confiar no notebook: ele disse que não sabia em vez de completar com conhecimento geral, que era o que a diretriz pedia.

## Checklist de entrega

- [x] Cada resposta citada no README mostra de qual fonte veio
- [x] Notebook abre pelo link e nenhuma fonte tem dado pessoal
- [x] Todo arquivo citado no README existe no repositório
- [x] Repositório público, nome em minúsculas e sem acento
