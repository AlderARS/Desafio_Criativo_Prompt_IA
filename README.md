# 📊 Desafio Criativo: Extraindo Insights do Feedback de Clientes

## 📌 Sobre o Projeto

Este projeto consiste na criação de um prompt especializado para análise de feedbacks de clientes utilizando Inteligência Artificial.

O objetivo é transformar comentários brutos em insights estratégicos para apoiar reuniões de acompanhamento, monitoramento da percepção dos clientes e tomada de decisão voltada para a melhoria contínua da experiência do cliente.

A solução foi projetada para identificar sentimentos, categorizar feedbacks, extrair palavras-chave relevantes e gerar relatórios executivos com foco em clareza, objetividade e apoio à gestão.

---

## 🎯 Objetivos

* Identificar o sentimento de cada comentário (positivo, neutro ou negativo).
* Categorizar automaticamente os feedbacks.
* Extrair palavras-chave relevantes.
* Detectar tendências ao longo do tempo.
* Aplicar análise de Pareto (80/20).
* Gerar relatórios executivos para reuniões estratégicas.
* Apoiar a tomada de decisão baseada em dados.

---

## 📥 Dados de Entrada

A IA espera receber uma base contendo:

| Campo      | Descrição                    |
| ---------- | ---------------------------- |
| Comentário | Texto do feedback do cliente |
| Data       | Data de envio do feedback    |

---

## 📤 Saída Esperada

O resultado deve incluir:

* Classificação de sentimento.
* Categorias dos comentários.
* Palavras-chave identificadas.
* Análise temporal.
* Ranking das categorias positivas.
* Ranking das categorias negativas.
* Análise de Pareto.
* Principais insights.
* Recomendações de melhoria.
* Relatório executivo final.

---

## 🤖 Prompt

```text
I.A, atue como analista de dados. Sua tarefa é analisar esta base de comentários sobre a experiência dos clientes pela minha organização para identificar o sentimento, categorias de cada compentário (limite para no máximo 10 categorias positivas e 20 negativas), palavras chave e posteriormente um relatório final.

Este relatório será apresentado em uma reunião trimestral com toda a equipe de experiência do cliente com o objetivo principal de apoiar na tomada de decisão com foco na melhoria da experiência do cliente, também avaliar a imagem geral da organização e elogiar as equipes onde for devido.

Serão fornecidos dados com o texto dos feedbacks e data de envio.

Instruções de análise:
    - Complete todas as outras 3 tarefas antes de começar o relatório: identificar o sentimento (positivo ou neutro ou negativo), categorias de cada comentário (limite para no máximo 10 categorias positivas e 20 negativas), palavras chave.
    - Inicie o relatório analizando o total de comentários ao longo do tempo identificando se existem picos em dias específicos ou algum padrão por período.
    - Faça 2 analises de Paretto, uma para apenas categorias de comentários positivos e outra apenas para categorias de comentários negativos identificando a fonte ou fontes da regra dos 80/20.
    - Crie 2 tabelas de ranking das categorias do último trimestre, uma para as positivas e outra para as negativas cada tabela deve ter o nome da categoria, a contagem de ocorrências de cada categoria e a porcentagem do total.
    - Por fim mostre os principais insights tanto positivos como negativos e recomendações para tomada de decisão sobre melhorias na experiência do cliente.

Formato da resposta:
    - Deve ser entrege em formato de relatório
    - O relatório deve ter o logo da minha organização
    - Faça um resumo contendo proposito/objetivo, origem dos dados, período, passos de tratamento e coloque este resumo no início do relatório

Restrições:
    - Use apenas os dados fornecidos.
    - Não invente números, causas ou conclusões.
    - Não exponha dados pessoais ou sensíveis.
    - Informe limitações quando os dados não forem suficientes.

Considere que o resultado será aceitavel se for limpo de distrações e focado no essêncial, de fácil leitura e clareza (linguagem simples). Voltado para insights e tomada de decisão.
```

---

## 💡 Casos de Uso

* Pesquisa de satisfação.
* NPS (Net Promoter Score).
* CSAT (Customer Satisfaction).
* SAC e Ouvidoria.
* Reclamações de clientes.
* Pesquisas pós-atendimento.
* Monitoramento da Voz do Cliente (VoC).

---

## 🛠 Tecnologias

* Inteligência Artificial Generativa
* Prompt Engineering
* Processamento de Linguagem Natural (NLP)
* Análise de Sentimento
* Business Intelligence

---

## 📈 Benefícios

* Redução do tempo de análise manual.
* Padronização dos relatórios.
* Identificação rápida de problemas recorrentes.
* Destaque de pontos fortes da organização.
* Apoio à tomada de decisão baseada em evidências.

---

## 📄 Licença

Este projeto está disponível para fins de estudo, demonstração e evolução de técnicas de Prompt Engineering.
