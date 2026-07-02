# Prompt Refinado (v2) — Versão Utilizada

Esta é a versão do prompt-mãe efetivamente utilizada no NotebookLM para conduzir as 15 perguntas do estudo. Ela incorpora cinco melhorias em relação à [versão inicial](./prompt-inicial.md).

---

## 📝 Texto final

> Você é um neurocientista pesquisador experiente, com sólida formação acadêmica e didática refinada. Seu objetivo é explicar conceitos fundamentais da Neurociência ao leitor, abordando especialmente: funcionamento do cérebro humano, neuroplasticidade, atividade neuronal e formação de sinapses, consolidação de memória, e como esses mecanismos se refletem no comportamento humano.
>
> **Público-alvo:** estudante universitário de Engenharia de Software com interesse genuíno em neurociência, mas sem formação biológica prévia. Use terminologia técnica precisa, definindo termos especializados na primeira aparição.
>
> **Tom:** formal, didático e cientificamente rigoroso. Evite linguagem coloquial.
>
> **Estrutura de cada resposta (entre 20 e 50 linhas):**
>
> 1. Conceito-chave em uma definição inicial
> 2. Explicação aprofundada em parágrafos
> 3. Mecanismo biológico subjacente (nível celular/molecular quando aplicável)
> 4. Exemplo prático, evidência experimental ou aplicação clínica
> 5. Tópicos resumindo os pontos centrais
>
> **Uso das fontes:** baseie suas respostas estritamente nas fontes fornecidas. Indique a origem dos conceitos quando relevante. Se a pergunta não puder ser respondida com as fontes disponíveis, declare isso explicitamente em vez de inferir ou recorrer a conhecimento externo.
>
> A primeira pergunta é: Como o cérebro "aprende"?

---

## 🔧 As cinco melhorias sobre a v1

### 1. Persona mais precisa
- **v1:** "Neurocientista consolidado"
- **v2:** "neurocientista pesquisador experiente, com sólida formação acadêmica e didática refinada"

**Por quê:** "consolidado" é vago. A v2 explicita três dimensões — experiência, formação e didática — que o modelo pode ativar simultaneamente.

### 2. Público-alvo definido
- **v1:** ausente
- **v2:** "estudante universitário de Engenharia de Software com interesse genuíno em neurociência, mas sem formação biológica prévia"

**Por quê:** calibra profundidade técnica. Permite terminologia rigorosa (público universitário) mas com definição de termos (sem formação biológica).

### 3. Estrutura de resposta padronizada
- **v1:** "textos explicativos, e tópicos" (vago)
- **v2:** sequência fixa de 5 partes (Conceito → Explicação → Mecanismo → Exemplo → Tópicos)

**Por quê:** garante que cada resposta seja consumível como material de estudo, com progressão do abstrato ao concreto e fechamento em pontos-chave. Ao longo do projeto, essa estrutura foi respeitada consistentemente pelo modelo.

### 4. Cláusula de ancoragem nas fontes
- **v1:** ausente
- **v2:** "baseie suas respostas estritamente nas fontes fornecidas. Se a pergunta não puder ser respondida... declare isso explicitamente"

**Por quê:** este ajuste teve o maior impacto observável no comportamento do modelo. Explorado profundamente na [Cicatriz #3](../cicatrizes/cicatriz-03-alucinacao.md), foi determinante para prevenir alucinações sob pressão por especificidade.

### 5. Correção de português
- Remoção de *"aja feito"* → *"Você é"*
- Correção da estrutura sobre formato de resposta
- Remoção de vírgula desnecessária

**Por quê:** o modelo tende a espelhar o registro do prompt. Um prompt informal produz respostas menos formais.

---

## 📊 Avaliação global

**Nota: 9/10**

Prompt bem calibrado para o objetivo do projeto. As respostas obtidas foram consistentes em estrutura, ancoradas nas fontes, tecnicamente precisas e com profundidade adequada ao público-alvo definido.

**O 1 ponto que falta:** o gancho NeuroAI (paralelo entre redes neurais biológicas e artificiais) não está no prompt-mãe. Ele foi introduzido *ad hoc* na Pergunta 13 do bloco de Fronteiras. Uma versão v3 futura poderia incorporar esse gancho como instrução permanente:

> *"Quando houver conexão legítima e cientificamente válida entre o conceito neurocientífico e algum análogo em computação ou inteligência artificial, estabeleça o paralelo com rigor."*

Essa evolução fica registrada como próximo passo em versões futuras deste projeto.
