# Modelagem de um motor V8 no Autodesk Fusion

Estou modelando um motor V8 para ganhar prática com o Fusion. Acompanho as aulas do canal Learn It e registro aqui o que fiz em cada peça, quais ferramentas aparecem no processo e o que posso aproveitar em outros projetos.

![Bloco do V8 em perspectiva, com quatro cilindros em cada bancada](imagens/bloco-perspectiva.png)

## Etapa 1 · Bloco do motor

Concluí o bloco acompanhando as duas primeiras aulas. A peça tem duas bancadas inclinadas, cada uma com quatro aberturas para os cilindros. Na perspectiva acima dá para ver como as duas bancadas se encontram no centro. Nas vistas abaixo, cada ângulo ajuda a conferir uma parte diferente da geometria.

| Vista frontal | Vista lateral direita |
| --- | --- |
| ![Perfil frontal em V](imagens/bloco-frontal.png) | ![Quatro cilindros vistos pela lateral direita](imagens/bloco-direita.png) |
| O perfil mostra a inclinação das bancadas, o vale central e o recorte semicircular na base. | As quatro aberturas de uma bancada aparecem em sequência, com furos menores ao redor. |

![Vista superior das duas fileiras de cilindros](imagens/bloco-superior.png)

Pela vista superior, consigo comparar as duas fileiras de uma vez. Elas estão deslocadas entre si ao longo do bloco. Esse detalhe fica mais fácil de perceber olhando para os cilindros das extremidades.

### Ferramentas do Fusion nesta etapa

| Parte da peça | Ferramenta | O que ela permite fazer |
| --- | --- | --- |
| Corpo do bloco | Sketch (esboço) e Extrude (extrusão) | O esboço define um perfil plano. A extrusão dá comprimento a esse perfil para formar o sólido. |
| Furações | Hole (furo) | Define um furo a partir de sua posição e de parâmetros como diâmetro e profundidade. |
| Detalhes repetidos | Pattern (padrão) | Repete uma geometria a partir de uma operação inicial. Isso evita redesenhar o mesmo detalhe em várias posições. |
| Arestas arredondadas | Fillet (arredondamento) | Aplica um raio a uma aresta. Na vista frontal, as transições arredondadas ficam visíveis no fundo do vale entre as bancadas. |

Um aprendizado que posso levar para outra peça é procurar o que se repete antes de desenhar. Em uma placa com uma fileira de furos, por exemplo, posso definir o primeiro e usar um padrão para controlar a distribuição dos demais.

### Aulas que acompanhei

A modelagem segue o tutorial do canal **Learn It**. As capturas acima mostram o meu modelo no Fusion.

- [Primeira aula do bloco](https://youtu.be/u2e9FC4kr7I)
- [Segunda aula do bloco](https://youtu.be/MGczyQznXSo)
- [Playlist completa do motor V8](https://www.youtube.com/playlist?list=PLLm7Yjr9z_z25rrJWxH_SRSCWenc3xQQz)

**Próxima etapa da playlist** — cárter de óleo.

<!-- Para registrar a próxima peça, copie a estrutura abaixo e preencha fora deste comentário.

## Etapa 2 · Nome da peça

O que modelei e como a peça se relaciona com o conjunto.

![Detalhe que quero mostrar](imagens/nome-da-peca.png)

Ferramenta que usei, onde a apliquei e por que escolhi essa operação.
O que aprendi e em qual outro projeto poderia aplicar a mesma ideia.

[Aula de referência](URL)
-->
