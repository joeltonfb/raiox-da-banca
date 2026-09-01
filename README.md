# RaioX da Banca

Painel de análise do perfil de cobrança das bancas de concurso de enfermagem.

**Acesse:** https://SEU-USUARIO.github.io/raiox-da-banca/

## O que é

Um painel interativo que mede **como cada banca cobra**, a partir de um acervo
próprio de questões classificadas. A base atual reúne **3.530 questões** de cinco
bancas — CONSULPLAN, FGV, IBFC, IDECAN e Instituto AOCP — organizadas em
**193 provas**.

A unidade de análise é a **prova**, não a questão. Isso importa: um caderno com
574 itens de um único concurso valeria 574 votos numa contagem simples e
distorceria o perfil inteiro. Contando por prova, cada uma vale um voto.

## O que o painel responde

- **Mapa de prioridade** — cada tema em duas coordenadas: com que frequência
  aparece numa prova e quanto da prova ocupa quando aparece. Frequência sozinha
  engana.
- **Quanto cai de cada tema** — estimativa com intervalo de credibilidade e a
  resposta na unidade que interessa: quantas questões esperar numa prova.
- **Concentração** — quantos temas cobrem metade da prova, e quantos cobrem 80%.
- **Impacto do filtro** — o que muda no ranking quando você recorta por banca,
  esfera, cargo ou especialidade.
- **Tema por prova** — a matriz crua, onde o viés de amostra aparece a olho nu.
- **Proposições recorrentes** — casos em que a mesma proposição decide o
  gabarito em provas diferentes, incluindo as que atravessam bancas.

Todo recorte mostra **quanto dele dá para confiar**: número de provas efetivas,
heterogeneidade entre elas e avisos quando a amostra fica pequena demais para
sustentar a leitura.

## Como usar

Arquivo único e autossuficiente. Abre no navegador sem servidor, sem instalação
e sem internet — a única dependência externa é o Google Fonts, e a página
degrada bem sem ele. Funciona em tema claro e escuro.

## Sobre os dados

O painel publica **obra derivada**: rótulos de classificação, contagens
agregadas e resumos analíticos das proposições recorrentes. Ele **não contém
enunciados, alternativas ou gabaritos** — o vetor de questões guarda apenas
índices numéricos.

O acervo de origem e o código de extração e classificação não fazem parte deste
repositório.
