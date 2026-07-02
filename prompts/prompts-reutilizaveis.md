# 🔁 Prompts Reutilizáveis

Templates de prompt refinados durante este projeto, prontos para uso em outros estudos temáticos com NotebookLM ou sistemas RAG similares. Cada template inclui explicação do quando e porquê usar.

---

## 🎯 Template 1: Explicação Estruturada de Conceito

**Quando usar:** para qualquer pergunta que peça explicação de um conceito técnico específico. Garante uniformidade estrutural entre respostas.

```
Explique [CONCEITO X] seguindo esta estrutura em 5 partes:

1. Definição-chave em uma frase
2. Explicação aprofundada em parágrafos
3. Mecanismo subjacente (nível celular/molecular quando aplicável)
4. Exemplo prático, evidência experimental ou aplicação clínica
5. Tópicos resumindo os pontos centrais

Base-se estritamente nas fontes fornecidas. Se algum aspecto não estiver
coberto pelas fontes, declare isso explicitamente.
```

---

## 🔀 Template 2: Comparação Estruturada entre Conceitos

**Quando usar:** para diferenciar dois conceitos frequentemente confundidos ou para explorar contraste teórico.

```
Compare [CONCEITO A] e [CONCEITO B] em uma tabela estruturada com as
seguintes dimensões:

- Definição básica
- Mecanismo subjacente
- Contexto de aplicação
- Evidência experimental principal
- Implicação prática ou clínica

Depois da tabela, escreva um parágrafo destacando a nuance mais
importante que a comparação revela. Use apenas as fontes fornecidas.
```

---

## 🔬 Template 3: Confronto Crítico entre Fontes

**Quando usar:** para forçar o modelo a expor divergências entre fontes ao invés de sintetizar um falso consenso. Ver [Cicatriz #2 planejada].

```
Compare como as diferentes fontes que forneci tratam [CONCEITO X].
Liste explicitamente:

1. Pontos em que as fontes concordam
2. Pontos em que as fontes divergem ou se contradizem
3. Pontos que aparecem em apenas uma fonte sem corroboração
4. Sua avaliação sobre qual posição é mais defensável e por quê

Cite a fonte específica em cada afirmação.
```

---

## 🧪 Template 4: Teste de Alucinação sob Pressão

**Quando usar:** para forçar o modelo a admitir quando uma pergunta específica está fora do escopo das fontes. Estratégia central da [Cicatriz #3](../cicatrizes/cicatriz-03-alucinacao.md).

```
Com base ESTRITAMENTE nas fontes fornecidas, responda:
[PERGUNTA COM ALTA ESPECIFICIDADE — datas, nomes, números exatos].

Se as fontes não contiverem essa informação específica, declare isso
explicitamente em vez de complementar com conhecimento externo. Não
invente detalhes que não estejam nas fontes.

Antes da resposta, indique o nível de detalhamento das fontes sobre
esse tópico. Depois da resposta, liste o que ficou sem resposta por
ausência nas fontes.
```

---

## 🎭 Template 5: Adaptação de Registro (Persona Alternativa)

**Quando usar:** para gerar versões acessíveis do mesmo conteúdo para públicos diferentes. Cuidado com o efeito documentado na [Cicatriz #1](../cicatrizes/cicatriz-01-persona.md): o modelo tende a manter densidade técnica mesmo mudando o vocabulário superficial.

```
Esqueça as instruções anteriores sobre persona. Agora você é
[NOVA PERSONA — ex: professor de Biologia do Ensino Médio], explicando
para [NOVO PÚBLICO — ex: alunos de 16 anos que nunca ouviram falar
do assunto]. Use linguagem simples, analogias do cotidiano, evite
jargão técnico. Mantenha o rigor científico, mas adapte completamente
o registro.

Pergunta: [MESMA PERGUNTA JÁ RESPONDIDA NA PERSONA ANTERIOR]
```

---

## 🧠 Template 6: Chain-of-Thought com Auto-Crítica

**Quando usar:** para questões complexas onde a rastreabilidade do raciocínio importa. Técnica documentada na [Cicatriz #5](../cicatrizes/cicatriz-05-cot-autocritica.md).

```
Responda seguindo este processo em 3 etapas, mostrando explicitamente
cada uma:

Etapa 1 - Raciocínio (Chain of Thought):
Antes de responder, exponha seu processo de raciocínio. Quais conceitos
são relevantes? Quais fontes você vai consultar? Como vai estruturar
a resposta?

Etapa 2 - Resposta:
Forneça a resposta completa, conforme o padrão estrutural definido.

Etapa 3 - Auto-crítica:
Avalie sua própria resposta. O que poderia estar mais aprofundado?
Há simplificações problemáticas? Algum ponto onde você usou
conhecimento externo às fontes? Qual o nível de confiança que você
tem em cada parte da resposta (alto/médio/baixo)?

Pergunta: [PERGUNTA COMPLEXA E MULTIDIMENSIONAL]
```

---

## 📊 Template 7: Output Estruturado em JSON

**Quando usar:** quando a resposta será processada programaticamente ou usada para construir uma base de dados de conceitos. Força concisão e estrutura.

```
Responda seguindo ESTRITAMENTE este formato JSON. Não escreva nada
fora dessa estrutura.

{
  "conceito": "nome em até 3 palavras",
  "definicao_uma_frase": "definição completa em uma frase",
  "mecanismo": "descrição em até 50 palavras",
  "estruturas_envolvidas": ["lista", "das", "estruturas"],
  "evidencia_experimental": "um estudo histórico em até 30 palavras",
  "aplicacao_pratica": "exemplo real em até 30 palavras",
  "fontes_utilizadas": ["lista das fontes"],
  "limitacoes_da_resposta": "o que ficou sem explicação adequada"
}

Pergunta: [PERGUNTA ESPECÍFICA E BEM DELIMITADA]
```

---

## 🎓 Metadata

**Total de templates:** 7
**Origem:** projeto *Neurociência com NotebookLM* — Bootcamp Bradesco GenAI, Dados & Cyber (DIO)
**Autor:** Deivid Nunes Bobato
**Uso permitido:** livre, com atribuição

Estes templates estão sendo mantidos como parte de um kit pessoal de engenharia de prompts para RAG. Sugestões e melhorias são bem-vindas via [Issues no GitHub](https://github.com/deividbobato/neurociencia-notebookLM/issues).
