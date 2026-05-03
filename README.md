# Miniguia de Estudos — Cloud Computing com NotebookLM

> Caderno temático construído com auxílio de Inteligência Artificial (NotebookLM) como ferramenta de aprendizagem ativa. Projeto desenvolvido para o desafio da [DIO](https://www.dio.me/).

---

## 1. Contexto e Objetivos

### Assunto de interesse
**Cloud Computing — Fundamentos, Modelos de Serviço e os Três Grandes Provedores (AWS, Azure, GCP).**

A computação em nuvem é hoje a espinha dorsal da maior parte da infraestrutura de software no mundo. Entender os modelos de serviço, custos, segurança e os principais provedores é uma competência transversal: aparece em vagas de back-end, data, DevOps, SRE, segurança e arquitetura.

### Por que este tema?
- É **transversal**: praticamente toda stack moderna depende de algum serviço em nuvem.
- O mercado brasileiro pede certificações como **AWS Cloud Practitioner**, **AZ-900** e **Google Cloud Digital Leader** como porta de entrada.
- Permite estudar conceitos abstratos (modelos de serviço, responsabilidade compartilhada) e práticos (regiões, tipos de instância, billing) em paralelo.

### Objetivos de estudo
1. Diferenciar com clareza **IaaS, PaaS, SaaS e FaaS** com exemplos reais de cada provedor.
2. Mapear os **modelos de implantação** (pública, privada, híbrida, multi-cloud) e quando cada um faz sentido.
3. Entender o **modelo de responsabilidade compartilhada** e suas implicações em segurança.
4. Comparar serviços equivalentes entre **AWS, Azure e GCP** (compute, storage, banco, rede).
5. Compreender os **principais drivers de custo** em nuvem e como evitar surpresas no billing.
6. Construir um vocabulário sólido (glossário) para conversar com times de infraestrutura.

---

## 2. Curadoria de Fontes

Fontes abertas selecionadas e carregadas no NotebookLM. Foram escolhidas por serem **gratuitas, primárias (do próprio provedor ou de instituições reconhecidas) e atualizadas**.

| # | Fonte | Tipo | Por que entrou na curadoria |
|---|-------|------|------------------------------|
| 1 | [NIST SP 800-145 — The NIST Definition of Cloud Computing](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf) | PDF (oficial, NIST) | Documento curto e seminal — define formalmente os 5 atributos essenciais, 3 modelos de serviço e 4 modelos de implantação. Linguagem neutra, sem viés de fornecedor. |
| 2 | [AWS — Visão geral da computação em nuvem](https://aws.amazon.com/pt/what-is-cloud-computing/) | Web | Visão prática do maior provedor do mercado, com exemplos de casos de uso. |
| 3 | [Microsoft Learn — O que é computação em nuvem? (AZ-900)](https://learn.microsoft.com/pt-br/training/modules/describe-cloud-compute/) | Web (módulo de treinamento) | Material oficial do roteiro da AZ-900, com exercícios e quizzes embutidos. |
| 4 | [Google Cloud — What is Cloud Computing?](https://cloud.google.com/learn/what-is-cloud-computing) | Web | Perspectiva do GCP, útil para comparar terminologia entre os três grandes. |
| 5 | [CNCF Cloud Native Glossary](https://glossary.cncf.io/) | Web (glossário comunitário) | Glossário mantido pela Cloud Native Computing Foundation — referência neutra para termos cloud-native (containers, orquestração, observabilidade). |

> **Como reproduzir**: crie um novo notebook no [NotebookLM](https://notebooklm.google.com), use *Add sources → Website / PDF* e cole as URLs/arquivos acima.

---

## 3. Engenharia de Prompts e "Cicatrizes"

Esta seção documenta **as perguntas que funcionaram, as que falharam e o porquê**. O objetivo é mostrar o raciocínio, não só o resultado final.

Os prompts completos com versionamento (v1 → v2 → v3) e a discussão de troubleshooting estão em [`prompts/cicatrizes.md`](prompts/cicatrizes.md).

### Resumo dos aprendizados
- **Prompts genéricos retornam respostas genéricas.** "Explique cloud computing" devolveu uma resposta de blog. Quando ancorei em "use a definição do NIST SP 800-145 e cite o trecho exato", a qualidade subiu radicalmente.
- **NotebookLM responde melhor quando você nomeia a fonte.** Frases como *"de acordo com a fonte 1..."* ou *"comparando o que AWS e Azure dizem sobre IaaS..."* forçam citação cruzada.
- **Pedir formato estrutura o pensamento.** "Responda em uma tabela com colunas X, Y, Z" entrega um material já pronto para revisão.
- **Cuidado com perguntas muito amplas.** "Me ensine tudo sobre nuvem" gera resumos rasos. Quebrar em perguntas pequenas e encadeadas funciona melhor.
- **Peça contraexemplos.** "Dê um caso onde IaaS é a escolha errada" expõe nuances que perguntas afirmativas escondem.

Veja também a biblioteca de [`prompts/reutilizaveis.md`](prompts/reutilizaveis.md) — prompts prontos para qualquer tema, não só cloud.

---

## 4. Miniguia de Estudo (Entrega Final)

A entrega consolidada está organizada em três peças:

| Arquivo | Conteúdo |
|---------|----------|
| [`miniguia/01-resumos.md`](miniguia/01-resumos.md) | Resumos estruturados dos blocos: definição NIST, modelos de serviço, modelos de implantação, responsabilidade compartilhada, comparativo entre provedores, drivers de custo. |
| [`miniguia/02-glossario.md`](miniguia/02-glossario.md) | Glossário com os principais conceitos aprendidos. |
| [`miniguia/03-prompts-revisao.md`](miniguia/03-prompts-revisao.md) | Prompts reutilizáveis para revisar o tema no futuro (flashcards, simulados, comparativos). |

---

## 5. Como navegar este repositório

```
miniguia-estudos-notebooklm/
├── README.md                       # você está aqui
├── miniguia/
│   ├── 01-resumos.md               # resumos estruturados
│   ├── 02-glossario.md             # glossário
│   └── 03-prompts-revisao.md       # prompts para revisão futura
└── prompts/
    ├── cicatrizes.md               # engenharia de prompts: o que falhou e por quê
    └── reutilizaveis.md            # prompts genéricos para outros temas
```

---

## 6. Próximos passos pessoais

- [ ] Fazer o simulado gratuito da AWS Cloud Practitioner.
- [ ] Refazer este caderno com foco em **Kubernetes / cloud-native**.
- [ ] Praticar criando uma VM em cada um dos três provedores (camada gratuita).

---

*Repositório criado como parte do desafio "Construindo seu Primeiro Caderno Temático com NotebookLM" da DIO.*
