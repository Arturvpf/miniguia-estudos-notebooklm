# Prompts Reutilizáveis para Revisão

> Use estes prompts no NotebookLM (com as fontes do caderno carregadas) ou em qualquer LLM moderno para revisar Cloud Computing periodicamente.

---

## 1. Flashcards de revisão rápida

```
Atue como um tutor de cloud computing. A partir das fontes carregadas neste notebook,
gere 15 flashcards no formato:

Frente: [pergunta curta]
Verso: [resposta de no máximo 2 frases]

Cubra os seguintes blocos: definição NIST, modelos de serviço, modelos de implantação,
responsabilidade compartilhada, drivers de custo. Marque cada flashcard com [Fácil],
[Médio] ou [Difícil].
```

---

## 2. Simulado estilo certificação

```
Crie 10 questões de múltipla escolha (4 alternativas cada) no estilo da prova
AWS Cloud Practitioner / AZ-900, baseadas APENAS nas fontes deste notebook.

Para cada questão:
1. Apresente apenas o enunciado e as alternativas.
2. Ao final das 10, liste o gabarito comentado, citando qual fonte sustenta a resposta.

Distribua os tópicos: 3 sobre modelos de serviço, 2 sobre implantação, 2 sobre
responsabilidade compartilhada, 2 sobre custos, 1 sobre atributos NIST.
```

---

## 3. Comparativo cruzado entre provedores

```
Monte uma tabela markdown comparando AWS, Azure e Google Cloud para o serviço de
[INSIRA AQUI: ex. "object storage" / "kubernetes gerenciado" / "serverless"].

Colunas: Provedor | Nome do serviço | Unidade de cobrança | Limites de free tier
| Caso de uso típico.

Use apenas informações presentes nas fontes do notebook. Onde houver lacuna,
escreva "não coberto pelas fontes" em vez de inventar.
```

---

## 4. Explicação tipo "Feynman"

```
Explique [CONCEITO: ex. "modelo de responsabilidade compartilhada"] como se eu
tivesse 12 anos, em até 200 palavras, usando uma analogia do mundo real
(aluguel de imóvel, restaurante, transporte público — escolha a melhor).

Depois, em uma segunda seção, dê a definição técnica precisa baseada nas fontes,
citando qual fonte foi usada.
```

---

## 5. Identificar lacunas no meu conhecimento

```
Com base nas fontes do notebook, liste 10 conceitos importantes de cloud computing
que provavelmente NÃO foram cobertos em profundidade pelas minhas fontes atuais
e que valeria a pena estudar a seguir.

Para cada um, indique: o que é, por que importa, e em qual fonte externa eu
poderia aprender (com link).
```

---

## 6. Revisão "spaced repetition" semanal

```
Hoje é dia [X] da minha revisão de cloud computing. Faça 5 perguntas abertas
crescentes em dificuldade sobre o material, exigindo respostas de 2 a 4 frases cada.

Não me dê as respostas até que eu envie minhas tentativas. Quando eu responder,
corrija com base nas fontes, marcando o que acertei, o que faltou e o que está errado.
```

---

## 7. Cenário de arquitetura

```
Descreva um cenário de arquitetura em nuvem para o seguinte caso:
[INSIRA: ex. "uma loja online com picos de tráfego no Black Friday"].

Para o cenário:
1. Recomende um modelo de serviço (IaaS / PaaS / FaaS) e justifique.
2. Aponte 2 serviços específicos de AWS, Azure e GCP que se encaixariam.
3. Liste 3 riscos de custo e como mitigá-los.
4. Explique como o modelo de responsabilidade compartilhada se aplica aqui.

Cite a fonte do notebook que sustenta cada decisão.
```

---

## 8. Quiz relâmpago (5 minutos)

```
Faça 5 perguntas de verdadeiro/falso sobre cloud computing, com base estritamente
nas fontes deste notebook. Após eu responder, corrija e cite o trecho exato da
fonte que confirma ou refuta cada afirmação.
```
