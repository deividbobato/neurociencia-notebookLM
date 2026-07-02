# Prompt Inicial (v1) — Versão Descartada

Esta foi a primeira versão do prompt-mãe enviado ao NotebookLM. **Não é a versão utilizada no projeto final.** Está preservada aqui por transparência e para documentar o processo de refinamento.

---

## 📝 Texto original

> Meu objetivo é compreender cada vez mais diversos âmbitos da Neurociência, buscando entender o funcionamento do cérebro humano, a Neuroplasticidade, o funcionamento dos neurônios e a formação de sinapses, a consolidação de memória e de que forma a neurociência explica como isso se reflete no comportamento humano. Portanto, aja feito um Neurocientista consolidado, a fim de explicar tais funcionamentos. Use um tom formal para as respostas, estruturando-as entre textos explicativos, e tópicos. Responda entre 20, até 50 linhas por resposta.
>
> A primeira pergunta é: Como o cérebro "Aprende"?

---

## 🔍 Análise crítica desta versão

### ✅ O que já funcionava

- Definição clara de tema
- Especificação de persona ("Neurocientista consolidado")
- Especificação de tom (formal)
- Especificação de formato (texto explicativo + tópicos)
- Especificação de tamanho (20 a 50 linhas)

### ⚠️ Problemas identificados

**1. Erros de português comprometem o tom formal solicitado**
- *"aja feito"* → forma coloquial. O correto seria *"aja como"* ou *"responda como"*.
- *"Use um tom formal para as respostas, estruturando-as entre textos explicativos, e tópicos"* → vírgula desnecessária antes do "e"; preposição "entre" inadequada.

Contradição interna: o prompt pede tom formal mas ele mesmo não é formal. O modelo tende a espelhar o registro do próprio prompt.

**2. Faltou definir público-alvo**
"Formal" define registro, não profundidade técnica. Explicar neurociência para um leigo curioso, para um estudante de graduação ou para um colega cientista pede vocabulários completamente diferentes.

**3. Faltou instruir uso explícito das fontes**
Sem instrução, sistemas RAG podem complementar respostas com conhecimento paramétrico (do treinamento) sem sinalizar isso ao usuário. O prompt precisa ancorar o modelo explicitamente às fontes fornecidas.

**4. Estrutura de resposta vaga**
"Entre textos explicativos e tópicos" deixa aberto demais. Cada resposta pode sair com formato diferente.

**5. Ausência do gancho NeuroAI**
Como estudante de Engenharia de Software, o paralelo entre redes neurais biológicas e artificiais é um diferencial natural. Não aproveitá-lo seria desperdiçar contexto.

---

## 📊 Avaliação global

**Nota: 6/10**

Funcional, mas produziria respostas medianas. O modelo entregaria conteúdo correto, mas com formatação inconsistente, profundidade descalibrada e sem os diferenciais que tornariam este estudo específico e memorável.

**Consequência:** motivou o refinamento documentado em [`prompt-refinado.md`](./prompt-refinado.md).
