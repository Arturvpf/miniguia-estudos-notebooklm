# Engenharia de Prompts — Cicatrizes

> Documento "lessons learned" do uso do NotebookLM para estudar Cloud Computing. O foco é mostrar **como o prompt evoluiu** e **o que cada iteração ensinou**.

---

## Cicatriz 1 — O prompt vago

### v1 (falhou)
```
Explique cloud computing.
```

**O que aconteceu:** resposta genérica de blog, sem citar nenhuma das fontes carregadas. Um parágrafo genérico que poderia ter saído de qualquer lugar.

### v2 (melhor)
```
Explique cloud computing usando estritamente as fontes carregadas neste notebook.
Cite a fonte ao lado de cada afirmação importante.
```

**O que aconteceu:** começou a citar as fontes, mas a estrutura ainda era frouxa.

### v3 (final)
```
Com base nas fontes deste notebook, explique cloud computing seguindo esta estrutura:

1. Definição formal (use o NIST SP 800-145, fonte 1).
2. Os 5 atributos essenciais (lista, com 1 frase cada).
3. Por que isso importa para uma empresa hoje (1 parágrafo).

Cite a fonte ao final de cada item entre colchetes.
```

**Aprendizado:** **estruturar a resposta no próprio prompt elimina ambiguidade**. O modelo entrega exatamente o formato que você define, e fica muito mais fácil verificar.

---

## Cicatriz 2 — Comparar provedores sem inventar

### v1 (falhou)
```
Compare AWS, Azure e Google Cloud em todos os serviços que oferecem.
```

**O que aconteceu:** o NotebookLM começou a alucinar nomes de serviços que não estavam nas fontes (ex.: serviços antigos com nomes errados, mistura de catálogo). O escopo era amplo demais.

### v2 (melhor)
```
Compare AWS, Azure e Google Cloud apenas para serviços de computação (VMs)
e armazenamento de objetos. Use SOMENTE o que está nas fontes do notebook.
Onde a fonte não cobrir, escreva "não coberto".
```

**O que aconteceu:** o modelo passou a admitir lacunas, em vez de preenchê-las com chute.

**Aprendizado:** **dar permissão explícita para dizer "não sei"** reduz alucinação. Frases mágicas: *"se a fonte não cobre, escreva 'não coberto'"*, *"não infira além do que está escrito"*.

---

## Cicatriz 3 — A pergunta afirmativa que escondia nuance

### v1 (raso)
```
Quando devo usar IaaS?
```

**O que aconteceu:** lista de "quando usar" que praticamente vendia IaaS. Nenhuma crítica, nenhuma contraindicação.

### v2 (mais nutritiva)
```
Em quais cenários IaaS NÃO é a escolha certa?
Dê 3 exemplos concretos e, para cada um, sugira qual modelo (PaaS, SaaS, FaaS)
seria melhor e por quê. Use as fontes do notebook.
```

**Aprendizado:** **perguntas pelo negativo (contraexemplo) expõem nuances** que perguntas afirmativas escondem. Padrão útil: para qualquer "quando usar X", sempre fazer também "quando NÃO usar X".

---

## Cicatriz 4 — Pedir tabela em vez de texto corrido

### v1 (texto corrido)
```
Quais as diferenças entre os modelos de implantação (pública, privada, híbrida)?
```

**Resposta:** três parágrafos densos, difíceis de comparar lado a lado.

### v2 (estruturada)
```
Compare os modelos de implantação (pública, privada, híbrida, multi-cloud) em uma
tabela markdown com as colunas:
| Modelo | Característica principal | Vantagem-chave | Desvantagem-chave | Quando usar |

Use as fontes carregadas. Máximo 1 linha por célula.
```

**Aprendizado:** **pedir formato visual (tabela, bullets, json)** força o modelo a destilar. Funciona muito melhor para revisão.

---

## Cicatriz 5 — A âncora no NIST

### Descoberta acidental
Pedi *"defina os atributos essenciais da nuvem"* e recebi uma lista boa, mas variável a cada execução. Quando reformulei como:

```
Liste os 5 atributos essenciais de computação em nuvem EXATAMENTE como definidos
no NIST SP 800-145 (fonte 1). Mantenha os nomes no inglês original entre parênteses.
```

A resposta passou a ser **estável e verificável** — sempre os mesmos cinco, com os nomes oficiais.

**Aprendizado:** **ancorar em uma fonte primária específica** ("EXATAMENTE como no documento X") gera respostas reproduzíveis. Para preparação de prova, isso é ouro.

---

## Cicatriz 6 — Quando o NotebookLM "esquece" uma fonte

Em uma comparação entre AWS e Azure, o modelo simplesmente ignorou a fonte do GCP. Suspeitei e perguntei:

```
Quais fontes deste notebook você usou para responder à pergunta anterior?
Liste o nome de cada fonte consultada e indique uma que você NÃO consultou.
```

Ele admitiu ter ignorado a fonte 4 (Google Cloud) — o que me permitiu reformular a pergunta cobrindo os três provedores explicitamente.

**Aprendizado:** **pedir metadados sobre a própria resposta** ("quais fontes você usou?") é uma técnica de auditoria barata e muito eficaz no NotebookLM.

---

## Resumo das técnicas que funcionaram

| Técnica | Para quê serve |
|---------|----------------|
| Estruturar o formato dentro do prompt | Eliminar ambiguidade na resposta |
| Pedir contraexemplos / "quando NÃO" | Expor nuances escondidas |
| Permitir "não coberto pelas fontes" | Reduzir alucinação |
| Ancorar em fonte primária específica | Respostas reproduzíveis |
| Pedir tabela em vez de texto | Material pronto para revisão |
| Auditar quais fontes foram usadas | Detectar fontes ignoradas |
| Citar fonte ao lado de cada afirmação | Validar antes de confiar |

---

## Técnicas que NÃO funcionaram bem

- **"Resuma tudo"** — gera bullet soup raso, sem hierarquia.
- **"Me ensine X do zero"** — vira aula genérica que ignora as fontes.
- **Perguntas com mais de 3 sub-perguntas em uma só** — o modelo responde só uma ou mistura tudo. Melhor encadear.
- **Pedir opinião** ("qual é o melhor provedor?") — o NotebookLM tende a ficar evasivo; melhor pedir critérios objetivos.
