# Prompts Reutilizáveis (Genéricos)

> Templates de prompt que funcionam para **qualquer tema** estudado no NotebookLM.
> Substitua `[TEMA]` e `[FONTE]` conforme o caso.

---

## Curadoria — antes de carregar fontes

```
Estou montando um caderno temático no NotebookLM sobre [TEMA].
Sugira 5 fontes abertas (texto ou PDF) com:
- 1 documento oficial / institucional (ex.: norma, RFC, paper, white paper de provedor)
- 2 materiais didáticos de instituição reconhecida (universidade, big tech, fundação)
- 1 glossário ou referência de termos
- 1 visão crítica / contraponto

Para cada fonte: título, link, tipo, e 1 frase justificando a escolha.
```

---

## Onboarding rápido em um tema novo

```
Aja como um curador. Estou começando a estudar [TEMA]. Antes de mergulhar nas fontes,
me dê:

1. Um mapa mental textual com os 6 a 10 subtópicos principais.
2. Para cada subtópico, 1 frase sobre o que é e por que importa.
3. Sugestão de ordem de estudo (1º, 2º, 3º…).
4. 3 conceitos-armadilha que iniciantes costumam confundir.
```

---

## Resumo estruturado de uma fonte

```
Resuma a fonte [FONTE] seguindo esta estrutura:

- **Tese central** (1 frase)
- **3 a 5 ideias-chave** (bullets curtos)
- **Definições importantes** (termo: definição)
- **Limites/críticas** (o que a fonte NÃO cobre, ou onde ela é fraca)
- **Citação memorável** (1 trecho literal entre aspas, com referência à página/seção se houver)
```

---

## Comparação entre fontes

```
Tenho [N] fontes carregadas neste notebook sobre [TEMA].
Faça uma tabela markdown comparando-as nas colunas:

| Fonte | Definição que dá para [CONCEITO] | Profundidade (rasa/média/profunda) | Viés provável | Pontos exclusivos |

Onde houver discordância entre fontes, destaque com ⚠️.
```

---

## Detector de alucinação

```
Quais fontes deste notebook você usou para responder à pergunta anterior?
Liste cada uma e marque [usada], [parcial] ou [ignorada].
Para cada [ignorada], explique por que não a consultou.
```

---

## "Explique como se eu fosse..."

```
Explique [CONCEITO] em três níveis, em sequência, na mesma resposta:

1. **Para uma criança de 10 anos** (analogia do mundo real, máx. 100 palavras)
2. **Para um profissional adjacente** (ex.: dev explicando para PM, máx. 200 palavras)
3. **Para um especialista** (definição técnica precisa, terminologia formal, citando fontes)
```

---

## Geração de questões para autoavaliação

```
Gere 10 questões sobre [TEMA] com base nas fontes do notebook:
- 4 múltipla escolha (4 alternativas)
- 3 verdadeiro/falso
- 3 dissertativas curtas (resposta de 2 a 4 frases)

Não me dê as respostas ainda. Quando eu enviar minhas tentativas, corrija cada uma
citando o trecho da fonte que sustenta a correção.
```

---

## Lacunas e próximos passos

```
Com base nas fontes do notebook, identifique:

1. **5 conceitos** que aparecem mencionados mas NÃO são explicados em profundidade
   pelas fontes atuais.
2. Para cada conceito, sugira 1 fonte externa (com link) que cubra a lacuna.
3. Uma ordem recomendada para preencher essas lacunas.
```

---

## Glossário automático

```
Extraia das fontes do notebook um glossário com os 20 termos mais importantes
sobre [TEMA].

Formato:
**Termo** — definição (1 a 2 frases). [Fonte: nome ou número da fonte]

Ordene alfabeticamente. Onde duas fontes definirem o mesmo termo de forma diferente,
mostre as duas definições e marque a divergência.
```

---

## Resumo executivo de uma sessão de estudo

```
Acabei de passar [X] horas estudando [TEMA] usando este notebook.
Gere um resumo executivo com:

- 5 takeaways principais (1 frase cada)
- 3 conexões com outros temas que valem a pena explorar
- 2 perguntas em aberto que ficaram sem resposta nas fontes
- 1 ação prática que eu poderia fazer hoje para aplicar o aprendido
```
