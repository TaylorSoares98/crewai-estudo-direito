# CrewAI — Estudo de Direito Constitucional

Equipe de 4 agentes que transforma um tema da Constituição em material de estudo: resumo em linguagem simples, explicação dos princípios, questões estilo OAB com gabarito comentado e um tira-dúvidas.

## O que ele faz

| Agente | O que entrega |
|---|---|
| Tradutor da Constituição | `resumo_constituicao.md` — o tema explicado de forma simples, com exemplos do dia a dia |
| Professor de Princípios | `principios.md` — os princípios do tema e como caem em prova |
| Criador de Questões | `questoes.md` — 5 questões estilo OAB com gabarito comentado |
| Tira-Dúvidas | `resposta.md` — responde uma pergunta do aluno, com explicação, exemplo e o artigo que fundamenta |

O exemplo que já vem no notebook é **Direito Constitucional — Princípios Fundamentais (arts. 1º a 4º da CF/1988)**, com o texto oficial copiado do Planalto já colado. Os agentes só podem citar o que está nesse texto — a regra é não inventar artigo nem inciso.

## Como rodar (no Google Colab)

1. Suba o arquivo `crewai_constituicao_estudo.ipynb` no Colab (Arquivo → Fazer upload de notebook).
2. Salve sua chave gratuita do Gemini nos Segredos do Colab com o nome `GEMINI_API_KEY`.
3. Clique em **Executar tudo** e espere uns minutinhos.
4. Baixe os 4 arquivos no painel de arquivos do Colab.

## Como tirar uma dúvida

Depois de rodar uma vez, é só ir na célula do **TIRA-DÚVIDAS**, trocar a variável `pergunta` (ex.: `"O que é dignidade da pessoa humana?"`) e rodar só aquela célula. Não precisa rodar o notebook inteiro de novo. Para outro tema, troque a variável `tema` e cole o texto oficial do artigo em `texto_artigo`.

## Como mostrar para um estudante

Compartilhe o notebook pelo botão **Compartilhar** do Colab. Ele abre, coloca a própria chave gratuita do Gemini e roda com o tema dele. Ou mande os 4 arquivos gerados para ele estudar direto.

Mensagem pronta para mandar:

> Fiz um projeto que transforma um tema da Constituição em material de estudo: resumo simples, princípios explicados e questões estilo OAB com gabarito — e tem um tira-dúvidas, tu pergunta e ele responde com base no texto oficial. Quer testar? É só abrir o notebook no Colab e rodar.

## Atenção

Em Direito, um número de artigo errado muda tudo — e o modelo às vezes inventa. **Confira os artigos e números no texto oficial da Constituição, no site do Planalto, antes de usar para estudar ou compartilhar.**

## Tecnologias

Python, CrewAI, Google Gemini (via Colab), Google Colab.

## Autor

Taylor Soares Santos — graduando em Ciências Contábeis e em Análise e Desenvolvimento de Sistemas (Cruzeiro do Sul). Projeto do bootcamp DIO "Agentes de IA: Do Zero à Prática".
