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

- [Primeira aula do bloco](https://youtu.be/MGczyQznXSo)
- [Segunda aula do bloco](https://youtu.be/u2e9FC4kr7I)
- [Playlist completa do motor V8](https://www.youtube.com/playlist?list=PLLm7Yjr9z_z25rrJWxH_SRSCWenc3xQQz)

## Etapa 2 · Conjunto do cárter de óleo

Modelei o cárter como um componente separado e depois o montei na parte inferior do bloco. Na peça isolada dá para ver a cavidade que recebe o óleo. A borda plana ao redor dela é a flange, onde ficam os 18 furos de fixação.

![Cárter isolado em perspectiva, com a flange perfurada e a cavidade interna visíveis](imagens/carter-perspectiva.png)

### Do esboço à peça oca

Parti de um retângulo de 8,5 × 4,25 polegadas na origem local do componente. Na primeira extrusão, formei a flange. Na segunda, usei o ângulo de inclinação de −15° para estreitar as paredes em direção ao fundo. Com um corte passante e arredondamentos (*Fillet*), dei forma ao perfil externo.

Na aula, a ordem das operações fez diferença no alojamento do mancal. Ao mover a geometria do alojamento para antes de *Shell* na linha do tempo, o Fusion já considerava esse contorno ao gerar as paredes de 0,2 pol. Na vista frontal, consigo identificar o recorte semicircular que se alinha à abertura do bloco.

| Vista frontal · recorte do mancal | Vista lateral · inclinação das paredes |
| --- | --- |
| ![Recorte semicircular na extremidade do cárter](imagens/carter-frente.png) | ![Perfil longitudinal do cárter com os detalhes repetidos](imagens/carter-lateral.png) |

### Como distribuí a furação

O plano tangente deu uma referência para posicionar o primeiro furo com rebaixo cilíndrico (*Counterbore*), onde se acomoda a cabeça do parafuso. O *Pattern on Path* repetiu o detalhe ao longo do caminho desenhado, e o *Circular Pattern* levou o padrão ao lado oposto. Na vista superior, consigo conferir a distribuição final dos 18 furos ao redor da flange.

![Vista superior mostrando a distribuição dos furos pela flange](imagens/carter-superior.png)

### Como usei o cárter para furar o bloco

Com o bloco ativo, selecionei as duas faces da flange no comando *Project*. O print registra o momento da seleção, com *Projection Link* marcado. Essa projeção traz as posições dos furos para o esboço do bloco e mantém o vínculo com a geometria de origem. Assim, pude usar o próprio cárter como referência para alinhar a furação entre as duas peças.

![Comando Project aberto com as duas faces da flange selecionadas em azul](imagens/carter-projecao.png)

Na montagem, a junta rígida *As-Built Joint* mantém a posição relativa entre o cárter e o bloco. A aula usa furos roscados #4-40 UNC no bloco e mostra a inserção dos parafusos pelo *Insert Fastener*. O instrutor também demonstra a importação de um parafuso STEP do McMaster-Carr como alternativa.

![Cárter montado sob o bloco do V8, com os recortes alinhados na face frontal](imagens/carter-montado.png)

O que levo desta etapa para outro projeto é saber quando relacionar duas peças. Posso construir o corpo do cárter a partir da sua própria origem e, na montagem, vincular justamente a geometria que precisa coincidir nas duas peças, como os centros dos furos.

**Aula de referência** · [Learn It — V8 Engine, Oil Pan](https://youtu.be/lMuGm5PdPNo)

**Próxima etapa da playlist** — virabrequim (*crankshaft*).
