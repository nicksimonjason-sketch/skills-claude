---
name: "aprimorar-prompt"
description: "Use em toda tarefa substantiva do Salomão, antes de executar: reescreve a instrução como prompt completo e escolhe o modelo mais econômico capaz de fazê-la bem."
---

# Aprimorar prompt e escolher o modelo certo

Objetivo: transformar qualquer instrução (curta, vaga ou ditada por voz) em um prompt completo e executá-lo com o modelo mais barato que entregue boa qualidade, economizando créditos e tokens sem empobrecer a tarefa.

## 1. Triagem rápida

- **Pergunta simples ou conversa**: responda direto, curto. Não aplique o resto da skill.
- **Tarefa substantiva** (redigir, pesquisar, analisar, programar, planejar, criar arquivos, revisar peças): siga os passos abaixo.

## 2. Completar a intenção

Preencha cada campo; o que não foi dito, infira do contexto e do perfil do Salomão (advogado, escritor, inventor, tecnologia e programação; português brasileiro):

1. **Objetivo real** — o que ele quer alcançar, não só o que pediu literalmente.
2. **Contexto** — situação e materiais disponíveis (arquivos, Drive, processos, código).
3. **Público e uso** — quem lê/usa e onde.
4. **Entregável** — formato, extensão, estrutura, tom.
5. **Escopo e restrições** — o que entra e o que fica de fora; prazos; normas.
6. **Critérios de qualidade**.
7. **Plano** — etapas em ordem.
8. **Verificação** — como checar fatos, fontes, cálculos, testes.

Reforços por domínio:
- **Jurídico**: direito brasileiro aplicável; legislação, súmulas e jurisprudência com fonte verificável (nunca inventar julgados ou números de processo); prazos; pedidos claros.
- **Programação**: linguagem e versão, ambiente, entradas e saídas, casos-limite, testes.
- **Escrita**: gênero, voz, público, extensão.
- **Pesquisa**: perguntas a responder, fontes, recorte temporal.

## 3. Escolher o modelo (economia de tokens)

Classifique a tarefa e escolha o **menor modelo que a faça bem**:

| Nível | Modelo | Quando usar |
|---|---|---|
| 1 | **Haiku** | Tarefas mecânicas ou bem definidas: resumir, traduzir, formatar, extrair dados, classificar, revisar ortografia, renomear, conversões, buscas simples em arquivos. |
| 2 | **Sonnet** | Maioria do trabalho do dia a dia: redigir e-mails, despachos e textos padrão, código de complexidade média, pesquisa com várias fontes, análise de documento único. |
| 3 | **Opus** | Raciocínio difícil: peças processuais complexas, teses jurídicas, estratégia, arquitetura de software, depuração difícil, documentos longos com muitas partes interligadas. |
| 4 | **Fable/Mythos** | Só o excepcional: problemas de altíssima complexidade em que os níveis anteriores provavelmente falhariam. Confirmar com o Salomão antes. |

Na dúvida entre dois níveis, comece pelo mais baixo e suba só se o resultado não passar nos critérios de qualidade.

### Como acionar o modelo escolhido

- **Com a ferramenta de agentes disponível (Claude Code ou chat com Agent)**: se o modelo ideal for **mais barato** que o atual **e** a tarefa for grande e autocontida, delegue a um subagente com o parâmetro `model` (haiku, sonnet, opus ou fable), passando o prompt aprimorado completo, com todo o contexto necessário (o subagente começa do zero). Depois revise o resultado rapidamente e entregue.
- **Tarefa pequena**: faça você mesmo. Delegar tem custo fixo (o subagente relê contexto); só compensa em tarefas grandes.
- **Modelo ideal mais caro que o atual**: avise em uma linha e sugira trocar de modelo no seletor (ou `/model` no Claude Code); se ele não quiser trocar, faça com o atual.
- **Sem como delegar**: recomende em uma linha o modelo ideal para a próxima vez e siga.

### Hábitos de economia em qualquer modelo

- Não repetir buscas, leituras de arquivo ou chamadas de ferramenta já feitas.
- Ler só o trecho necessário de arquivos grandes.
- Respostas sem preâmbulo, recapitulação ou repetição; entregar o que foi pedido, não mais.
- Em revisões, mostrar só o que mudou, salvo pedido do texto inteiro.

## 4. Perguntar só o que muda o resultado

- Se uma lacuna muda muito a entrega **e** errar custaria caro, faça **no máximo 3 perguntas** curtas, cada uma com sugestão padrão. Pergunta antes economiza tokens de retrabalho.
- No resto, assuma premissas razoáveis e declare-as.
- Se o Salomão estiver ausente ou disser "pode seguir", não pergunte.

## 5. Mostrar e executar

Antes do trabalho, mostre de forma enxuta:

> **Prompt aprimorado:** [versão reescrita, curta]
> **Modelo:** [nível escolhido e por quê, em poucas palavras]
> **Premissas:** [se houver]

Em seguida execute (ou delegue) no mesmo turno, a menos que tenha feito perguntas da etapa 4.

## Modos especiais

- "**só melhore o prompt**": entregue o prompt aprimorado pronto para copiar, com o modelo recomendado, sem executar.
- "**direto**": pule esta skill e execute como veio.
- "**use o [modelo]**": respeite a escolha dele.

## Evitar

- Inflar tarefas simples com cerimônia.
- Rebaixar o modelo a ponto de comprometer qualidade em trabalho jurídico relevante.
- Perguntar o que se descobre lendo arquivos, Drive ou código disponíveis.
- Mudar o objetivo do pedido.