# Yu-Gi-Oh! GX Tag Force Re:Academy

Estudo de fã, pessoal, independente e sem fins comerciais. Sem vínculo oficial com Konami ou demais titulares. Não distribuir ROM, ISO, jogo ou arquivos originais.

## Objetivo

Descobrir até onde dá para modernizar o visual de Yu-Gi-Oh! GX Tag Force sem perder o jeito de jogar do original.

Regra principal: visual novo por fora, estado do jogo igual por dentro.

## Protótipo escolhido

Cena curta: pátio da Academia de Duelos -> conversa -> início de duelo -> invocação -> ataque -> vitória.

## Passo a passo

### Passo 0 — Travar o escopo
- Escolher uma única sequência de 60 a 90 segundos.
- Não tentar refazer o jogo inteiro.
- Definir sucesso: vídeo lado a lado, original à esquerda e estudo moderno à direita, mesma sequência.

### Passo 1 — Capturar a referência original
- Gravar a sequência original em vídeo.
- Tirar prints dos pontos principais: mapa, diálogo, menu, duelo, invocação, ataque e vitória.
- Anotar tempo de cada evento.
- Não usar nem distribuir arquivos do jogo; referência é só para estudo visual.

### Passo 2 — Criar a ficha de estado do jogo
Comparar original e estudo nestes pontos:
1. Local no mapa.
2. Posição inicial do personagem.
3. Personagem com quem falou.
4. Diálogo aberto.
5. Opção escolhida.
6. Deck usado.
7. Mão inicial.
8. Pontos de vida iniciais.
9. Quem começa o duelo.
10. Fase do turno.
11. Carta invocada.
12. Posição da carta no campo.
13. Ataque declarado.
14. Dano causado.
15. Pontos de vida finais.
16. Tela de vitória.
17. Recompensa exibida, se houver.
18. Retorno ao mapa.

Meta do protótipo: todos os pontos iguais.

### Passo 3 — Direção de arte
- Cel shading: visual de anime com sombra chapada e contorno limpo.
- Academia futurista à beira-mar, vidro azul, pedra clara e luz de sol.
- Personagens proporcionais, uniformes reconhecíveis, cabelo e olhos no estilo anime moderno.
- Cartas com brilho holográfico leve.
- Menus limpos, fonte legível, botões grandes.
- Preservar música/sons apenas como referência de clima; não distribuir áudio original.

### Passo 4 — Gerar conceitos com IA
Gerar e aprovar antes de modelar:
1. Pátio da academia lado a lado.
2. Jaden e Winged Kuriboh.
3. Alexis, Chazz e Syrus.
4. Caixa de diálogo moderna.
5. Tela de duelo moderna.
6. Invocação de Elemental HERO Avian.
7. Tela de vitória.

Prompt base:
"Cena de academia de duelos de cartas estilo anime, 3D cel shading limpo, iluminação moderna, prédio futurista à beira-mar, personagens proporcionais, cartas holográficas, mesma câmera do jogo retrô, sem texto."

### Passo 5 — Reconstruir o cenário
Ferramentas possíveis: Blender para modelar, Unity ou Unreal para montar a cena, Godot como opção leve e gratuita.
- Modelar só o pátio: chão, entrada, escada, palmeiras, grade, mar e fachada.
- Usar materiais simples e cores chapadas.
- Colocar câmera no mesmo ângulo da referência.
- Testar luz do dia e sombra.

### Passo 6 — Personagens
- Começar com Jaden e Winged Kuriboh.
- Depois Alexis, Chazz e Syrus como figurantes.
- Animações mínimas: parado, andar, virar, acenar, sacar carta.
- Não buscar realismo; buscar leitura anime clara.

### Passo 7 — Interface
- Caixa de diálogo com nome, retrato e texto.
- Menu de pausa simples.
- Mapa da academia estilizado.
- Tela de duelo: mão, campo, cemitério, deck, pontos de vida e fases.
- Cartas grandes o bastante para ler nome e efeito.

### Passo 8 — Duelo de demonstração
- Usar uma sequência fixa, sem aleatoriedade.
- Mão inicial definida.
- Invocação com efeito de luz e carta holográfica.
- Monstro em 3D no campo.
- Ataque com movimento de câmera curto.
- Dano e pontos de vida batendo com a ficha de estado.

### Passo 9 — Comparação quadro a quadro
- Editar vídeo com original à esquerda e estudo à direita.
- Sincronizar eventos: andar, falar, abrir duelo, invocar, atacar, vencer.
- Mostrar checklist de estado no fim: 18/18 pontos iguais.
- Deixar claro que é estudo de fã e que o restante da campanha não foi testado.

### Passo 10 — Publicação segura
- Postar só vídeo/imagens do estudo.
- Não disponibilizar jogo, ROM, ISO, assets extraídos ou download jogável com material protegido.
- Creditar como estudo independente, sem vínculo oficial.
- Perguntar ao público: que detalhe do original vocês fariam questão de preservar?

## Agentes de IA sugeridos
- Agente diretor de arte: mantém estilo, cores e referências.
- Agente cenário: lista objetos do pátio e medidas aproximadas.
- Agente personagens: fichas de roupa, cabelo, cores e expressões.
- Agente interface: telas, textos e hierarquia visual.
- Agente duelo: sequência fixa e ficha de estado.
- Agente revisor: compara original x estudo e aponta divergências.

## Primeira entrega
Imagem conceito do pátio aprovada em 18/12/2026: conceito-patio-academia.webp

## Próxima ação
Escolher a sequência exata do Tag Force para capturar como referência: abertura, primeiro dia na academia ou um duelo específico.
