# 🧠 Neurociência com NotebookLM

> Caderno temático sobre Neurociência — neuroplasticidade, memória, comportamento e as fronteiras entre cérebro biológico e inteligência artificial — construído com o Google NotebookLM como sistema RAG sobre 19 fontes curadas.

**Autor:** Deivid Nunes Bobato
**Contexto:** Projeto final do módulo *IA Generativa: Fundamentos, Prompting e Aplicações* do **Bootcamp Bradesco — GenAI, Dados & Cyber** (DIO)
**Ferramenta principal:** [Google NotebookLM](https://notebooklm.google.com/)
**Repositório:** [github.com/deividbobato/neurociencia-notebookLM](https://github.com/deividbobato/neurociencia-notebookLM)

---

## 📖 Contexto e Objetivos

Este projeto documenta um estudo estruturado em Neurociência conduzido através do **NotebookLM**, ferramenta de IA generativa do Google baseada em RAG (Retrieval-Augmented Generation). O objetivo foi duplo:

1. **Aprofundar conhecimento próprio** em um tema de interesse pessoal — a neurociência, com foco em neuroplasticidade, formação de memória e o comportamento humano — abordagem que naturalmente conversa com meu interesse em Inteligência Artificial e Engenharia de Software.

2. **Praticar engenharia de prompts aplicada** a um sistema RAG real, documentando não apenas as respostas obtidas, mas também as *cicatrizes* — os aprendizados sobre limitações, alucinações e comportamentos inesperados do modelo.

A escolha do tema não foi acidental: como estudante de Engenharia de Software com interesse em NeuroAI, este projeto foi desenhado para explorar deliberadamente os paralelos legítimos entre redes neurais biológicas e artificiais, bem como as fronteiras onde essa analogia se rompe.

---

## 🗂️ Estrutura do Repositório

```
neurociencia-notebookLM/
├── README.md                      ← você está aqui
├── prompts/
│   ├── prompt-inicial.md          ← primeira versão do prompt-mãe (v1)
│   ├── prompt-refinado.md         ← versão final utilizada (v2)
│   └── prompts-reutilizaveis.md   ← templates para uso futuro
├── respostas/
│   ├── 01-fundamentos.md          ← neurônio, sinapse, aprendizado
│   ├── 02-plasticidade.md         ← neuroplasticidade e LTP
│   ├── 03-memoria.md              ← tipos de memória e anatomia
│   ├── 04-comportamento.md        ← hábitos e modulação externa
│   ├── 05-fronteiras.md           ← NeuroAI e desafios em aberto
│   └── 06-extra-literacia.md      ← importância pública da neurociência
├── cicatrizes/
│   ├── cicatriz-01-persona.md     ← mudança de registro (neurocientista → prof. ensino médio)
│   ├── cicatriz-03-alucinacao.md  ← teste de honestidade sob pressão
│   └── cicatriz-05-cot-autocritica.md ← chain-of-thought + auto-avaliação
├── fontes/
│   └── fontes-utilizadas.md       ← curadoria comentada das 19 fontes
└── miniguia/
    └── glossario.md               ← 20+ termos-chave da neurociência
```

---

## 🎯 Arquitetura do Estudo: 15 Perguntas em 5 Blocos

O NotebookLM foi guiado por uma sequência deliberadamente planejada de perguntas, indo do **micro** (molécula, célula) para o **macro** (comportamento, cognição), terminando no **meta** (fronteiras NeuroAI e limites do conhecimento):

| Bloco | Tema | Perguntas |
|-------|------|-----------|
| 🧱 **1. Fundamentos** | O substrato físico do sistema nervoso | Aprendizado, neurônio, sinapse |
| 🔄 **2. Plasticidade** | Como o cérebro se reconfigura | Tipos de neuroplasticidade, LTP |
| 💾 **3. Memória** | Como o cérebro armazena experiência | Tipos de memória, hipocampo, CREB |
| 🧬 **4. Comportamento** | Como circuitos moldam ação | Hábitos, modulação por ambiente |
| 🤖 **5. Fronteiras** | Onde biologia encontra computação | Redes neurais bio × artificiais, desafios em aberto |

As respostas completas estão organizadas em [`/respostas`](./respostas).

---

## 🩹 Engenharia de Prompts: as Cicatrizes

Além das perguntas de conteúdo, foram conduzidos três testes deliberados de comportamento do NotebookLM — as **cicatrizes**. Cada uma explorou uma dimensão diferente do modelo:

### [Cicatriz #1 — Mudança de Persona](./cicatrizes/cicatriz-01-persona.md)
Teste de mudança radical de registro: neurocientista pesquisador → professor de Biologia do Ensino Médio.
**Descoberta:** o modelo adapta a *casca linguística* mais rapidamente que a *densidade conceitual*.

### [Cicatriz #2 — Teste de Alucinação sob Pressão](./cicatrizes/cicatriz-03-alucinacao.md)
Pressão por especificidade histórica (datas, coautores de Eric Kandel) provavelmente fora do escopo das fontes.
**Descoberta:** a *cláusula de escape* ("declare se não estiver nas fontes") é cirúrgica na prevenção de alucinações.

### [Cicatriz #3 — Chain-of-Thought + Auto-crítica](./cicatrizes/cicatriz-05-cot-autocritica.md)
Pedido explícito de raciocínio faseado (planejamento → resposta → auto-avaliação).
**Descoberta:** CoT genuíno é possível em RAG, e auto-crítica funciona parcialmente — o modelo admitiu uso de conhecimento externo.

Cada cicatriz está documentada com: hipótese, prompt, resultado, aprendizado e implicação prática.

---

## 📚 Curadoria de Fontes

Foram utilizadas **19 fontes** distribuídas em uma pirâmide de rigor:

- **Camada científica primária** — 2 documentos acadêmicos (TCC USP sobre neuroplasticidade e AVE; artigo integrativo do Journal of Medical and Biosciences Research, 2025)
- **Camada acadêmica** — USP, PUCRS, PUCPR, Ciências e Cognição, Kenhub
- **Camada didática** — 5 vídeos do YouTube (incluindo Dra. Patrícia Brocardo)
- **Camada base introdutória** — 6 verbetes da Wikipedia (Behaviorismo, Comportamento humano, Memória humana, Neurociência, Neurônio, Sinapse)

A lista completa comentada está em [`/fontes/fontes-utilizadas.md`](./fontes/fontes-utilizadas.md).

---

## 🧭 Miniguia de Estudo

Como entrega final consolidada, o projeto oferece:

1. **Resumos estruturados por bloco temático** (em [`/respostas`](./respostas))
2. **Glossário de conceitos-chave** (em [`/miniguia/glossario.md`](./miniguia/glossario.md)) — 20+ termos definidos, incluindo LTP, CREB, BDNF, sinaptogênese, Lei de Hebb, entre outros
3. **Prompts reutilizáveis** (em [`/prompts/prompts-reutilizaveis.md`](./prompts/prompts-reutilizaveis.md)) — templates para replicar essa metodologia em outros temas

---

## 🎓 Aprendizados Consolidados

Ao final do processo, alguns insights se destacam:

1. **Prompts iniciais raramente são bons — refiná-los é o trabalho real.** A primeira versão do prompt-mãe foi avaliada como 6/10; a versão refinada, 9/10. A diferença esteve em cinco ajustes: definir público-alvo, estruturar o formato de resposta, instruir uso das fontes, corrigir português e aproveitar o gancho NeuroAI.

2. **Sistemas RAG bem instruídos são confiáveis — mas isso depende de "cláusulas de escape".** A instrução *"declare se não estiver nas fontes"* mudou completamente o comportamento do modelo sob pressão.

3. **Chain-of-Thought não é teatro — quando bem-desenhado.** O modelo demonstrou capacidade real de planejar antes de responder, e de reconhecer honestamente as próprias limitações.

4. **Conhecimento paramétrico escapa mesmo em RAG estrito.** Fatos muito consolidados (como "Kandel ganhou o Nobel em 2000") tendem a aparecer mesmo quando não estão nas fontes. Isso é limite, não bug — e deve ser reconhecido.

5. **Estrutura de resposta é vetor de qualidade.** Impor uma estrutura fixa (Conceito → Explicação → Mecanismo → Exemplo → Tópicos) fez cada resposta virar material de estudo real, não texto solto.

---

## 🔗 Conexão com Meu Perfil Técnico

Este projeto foi conduzido enquanto trabalho formalmente em transição para carreira em tecnologia, cursando **Engenharia de Software** na UniAmérica (Foz do Iguaçu, PR). Meu interesse em Neurociência é alimentado pelo perfil interdisciplinar que molda a forma que vejo o mundo, e conversa diretamente com meus objetivos técnicos: **Engenharia de Dados**, **Backend** e — em horizonte mais longo — **Perícia Digital Forense**.

A escolha de aproveitar o Projeto Final do módulo de IA Generativa para aprofundar em um tema que me interessa pessoalmente (em vez de escolher algo genérico) foi deliberada: portfólios técnicos que revelam curiosidade e pensamento sistêmico do autor tendem a ser mais memoráveis que portfólios que apenas cumprem requisitos (:

---

## 📬 Contato

- **GitHub:** [@deividbobato](https://github.com/deividbobato)
- **E-mail:** bobato.dede@gmail.com
- **Localização:** Foz do Iguaçu, PR — Brasil

---

## 📄 Licença

Este projeto está sob licença [MIT](./LICENSE). Você pode reutilizar a estrutura, prompts e metodologia livremente, com atribuição.

---

*Projeto desenvolvido entre maio e julho de 2026 como parte da minha jornada de aprendizado contínuo em IA aplicada.*
