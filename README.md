# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

## Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```

---

## Minha entrega

### Configure

Usei o DIO Agent no Claude Code, pelo aplicativo do Claude no Windows. Abri a pasta do projeto, enviei o prompt de apresentação e ele respondeu como DIO Agent, listando como pode ajudar nos meus estudos.

![DIO Agent se apresentando](prints/1-configure.png)

### Estudar

Pedi a explicação de dois conceitos: skill e harness. O agente comparou com uma cozinha: o modelo de IA é o cozinheiro, o harness é a cozinha e a skill é a receita.

![Explicação de skill e harness](prints/2-estudar.png)

### Praticar

Usei o exemplo do desafio: somar os números de 1 até N, com um código que imprimia só o último número. O agente não entregou a resposta. Ele mostrou que o `=` substitui o valor da variável e propôs um teste no papel com N = 3.

![Dica do agente para o desafio da soma](prints/3-praticar-dica.png)

A partir da dica, cheguei ao `soma += i`.

![Momento em que destravei o desafio](prints/3-praticar-destravou.png)

### Planejar

Pedi um plano para o Bootcamp Santander 2026 - AI Java Back-end, com 2 horas por dia, de segunda a sexta. O agente montou um cronograma de 8 semanas com os módulos da trilha, marcos de progresso e pontos de atenção.

![Cronograma de 8 semanas](prints/4-planejar-cronograma.png)

Depois, detalhou a primeira semana dia a dia.

![Detalhe da semana 1](prints/4-planejar-semana-1.png)

### Bônus: meu próximo passo

Contei que quero construir um aplicativo para uma clínica de fisioterapia e Pilates. O agente recomendou a Formação Desenvolvimento de SaaS com IA e Claude Code e explicou os motivos.

![Caminho recomendado na Carreira AI Builder](prints/5-bonus-caminho.png)

Também pedi uma versão visual das minhas possibilidades.

![Mapa da Carreira AI Builder](prints/5-bonus-mapa.png)

### Como foi para você

Foi minha primeira experiência utilizando o DIO Agent. O que mais me chamou a atenção foi conhecer o potencial dessa ferramenta e a quantidade de recursos que ela pode oferecer para facilitar meus estudos, esclarecer dúvidas e orientar meu desenvolvimento profissional.

Achei um pouco difícil ou estranho no início entender como funcionam as skills e o harness, mas, durante a prática, consegui compreender melhor como esses recursos trabalham em conjunto.

Nos meus estudos, pretendo utilizar o agente para organizar minha rotina de aprendizado, aprofundar meus conhecimentos em programação, praticar desafios de código e desenvolver projetos reais com o auxílio da inteligência artificial. Também pretendo utilizá-lo para orientar minha evolução na carreira AI Builder e transformar minhas ideias em soluções funcionais.
