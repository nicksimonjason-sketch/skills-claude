---
name: "gerar-resumo-faj"
description: "Use quando surgir uma nova pauta de sessão do FAJ no Drive e for preciso gerar o Resumo da Sessão no padrão dos anteriores."
---

# Gerar Resumo da Sessão do FAJ

## 1. Localizar os arquivos
- Pasta Google Drive "Resumo do FAJ" (https://drive.google.com/drive/folders/1B2x282QGVU8z19h4r1uCbAsJXU07Pq61) > "Resumos do FAJ" > ANO > "NN. Mês" (sessão extra tem pasta própria, ex. "08. Agosto - Sessão Extra").
- Na pasta do mês: "Pauta Nª Sessão Ordinária FAJ - DD.MM.AAAA.pdf" e os PDFs "NN. SEI XXXXX-X.pdf" (NN = número do item na pauta). Os nomes podem variar (ex.: "SEI_01.0005...pdf" sem prefixo NN; pauta de "Sessão Extraordinária"): ligue cada PDF ao item da pauta pelo número SEI.
- Confira a numeração da sessão na própria pauta e no resumo anterior. Se um texto do usuário (ex.: convocação) trouxer outro número, avise da divergência e siga a pauta.
- Se o mês não for informado, use a pasta mais recente que tenha pauta e nenhum RESUMO.

## 2. Reler o padrão antes de escrever
- Regra principal: Claude Doc "Estrutura padrão do Resumo do FAJ" https://claude.ai/artifact/Knn6U2Pd2R4RhiejR3Sd9e (modelos por tipo, frases fixas, exemplo).
- Consulte também 1 ou 2 resumos recentes (137ª em diante) na pasta do ano para conferir o tom.

## 3. Ler a pauta e cada processo
Para cada item da pauta, leia o PDF do processo e identifique o tipo de custeio:
- Evento externo: inscrição + passagens + diárias.
- Curso interno por horas-aula (Res. FAJDPE-BA 001/2024).
- Palestrante: honorários + passagem + hospedagem (art. 9º §3º).
- Plataforma/SaaS.
- Programa de Produtos Informacionais (Res. 007/2024).
- Evento institucional/cultural.
- Suplementação de valor.
- Casos raros: aquisição de bens, fomento à titulação, restituição/caso omisso.
- Matéria normativa sem custeio.

## 4. Escrever cada item
Formato do cabeçalho:
"NN. Processo SEI n.º X – [Ad Referendum –] Assunto – Autoria: Nome, Cargo."
Campos (sempre presentes; use "Indeterminado" ou "Não se aplica" quando couber): Servidor(a), Resumo, Vagas, Público-Alvo, Valor total.

Resumo:
- Um único parágrafo, em 3ª pessoa, abrindo com "Trata-se de..." ou "Cuidam-se os autos de...".
- Seja conciso, direto e objetivo: nada de repetições nem detalhes desnecessários. Cada informação aparece uma única vez.
- Ordem sugerida: quem encaminhou e o objetivo do custeio; o que é o projeto/evento; o essencial da proposta (fases, módulos ou itens, sem listar tudo); fundamento da contratação, se houver; manifestações das unidades técnicas (CTI, DMI, CAE etc.) resumidas numa só frase; valor total em negrito, com prazo e condição de faturamento; parecer da ESDEP como unidade gestora; fecho de encaminhamento ao Conselho.
- Custo: decomponha só quando o tipo de custeio pedir (evento externo, palestrante, horas-aula). Em plataforma/contrato, informe o valor total e o prazo, e diga que o faturamento segue o cronograma, sem detalhar parcelas mensais.
- PCA: mencione só se os autos falarem dele. Se não falarem, omita a frase.
- Destaque em negrito o nome do projeto ou evento e o valor total.
- Modelo de referência (plataforma): o Resumo do Projeto DPE ANALYTICS no "RESUMO FAJ 16ª Extraordinária" (12. Dezembro - Sessão Extra, 2026), escrito pelo próprio usuário.
- Valores em R$ com o valor por extenso entre parênteses.
- Use só o que está nos autos. Não invente dados.

## 5. Gerar o documento
- Crie um Google Doc novo "RESUMO FAJ Nª" na mesma pasta do mês (monte em HTML em /home/user e faça upload via Drive create_file, convertendo para Google Doc).
- Formatação igual aos resumos de 2026 (ex.: 141ª): fonte Times New Roman 12 no documento todo; os 5 campos (Servidor(a), Resumo, Vagas, Público-Alvo, Valor total) em lista com marcador (•, recuo 36pt, <ul> no HTML), rótulo em negrito e texto justificado.
- Servidor(a): use "Salomão Brito", salvo indicação em contrário do usuário.
- O link do YouTube não vem da pauta: deixe um placeholder e peça ao usuário. Ele costuma mandar o texto da convocação. Extraia dali só a URL.

## 6. Entregar
- Antes de entregar, revise cada Resumo: corte repetições, confira valores e números SEI nos autos e confira se não sobrou nenhum placeholder além dos pendentes.
- Envie o link do doc e liste, em poucas linhas, o que ficou pendente (link do YouTube, dados ausentes nos autos).
- Quando o usuário pedir um ajuste pontual, mude só o que ele pediu.
- Escreva sempre em português.