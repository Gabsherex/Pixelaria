# Pixelaria

Editor de pixel art e animação em português. Desenhe no celular ou no computador, ajuste poses com barras de movimento e edite o código PXL+ na mesma tela.

**[Baixar o editor](https://github.com/Gabsherex/Pixelaria/raw/refs/heads/main/index.html)**

Salve o arquivo `index.html` e abra-o no navegador. O editor funciona offline, sem instalação. O código, os personagens e os ícones estão no próprio HTML.

## Primeiros passos

1. Escolha **Personagens** ou **Ícones** e toque em uma miniatura.
2. Para Kaito ou Tilly, escolha a animação no menu abaixo das miniaturas.
3. Pause a reprodução, selecione um quadro e mova as barras em **Camadas**. Use o lápis para retocar pixels daquele quadro.
4. Salve o projeto em **TXT** para preservar as barras e os tempos. Use **PNG** para um quadro ou **GIF** para a animação.

O navegador mantém um rascunho local. Baixe o TXT antes de trocar de projeto para guardar uma cópia independente.

## Galeria de 20 animações

| Projeto | Resolução | O que explorar |
| --- | --- | --- |
| Kaito | 50 × 50 | Combo, guarda, corrida, soco e chute |
| Tilly | 32 × 32 | Caminhada em oito direções, juntas ou separadas |
| Papai Noel | 100 × 100 | Aceno, piscada e movimento da barba |
| Baltazar | 256 × 224 | Expressões, olhar e articulação do braço |
| Ícones | 32 × 32 | Coração pulsante, rubi brilhante, moeda girando e poção borbulhando |

## Padrão de qualidade artística

**A qualidade visual tem prioridade sobre a economia de código.** Estas orientações valem para artistas e IAs que criam ou revisam projetos no Pixelaria.

1. **Estude uma referência da galeria antes de desenhar.** Observe a transferência de peso nos golpes de Kaito, a mudança de silhueta nas oito direções de Tilly, o movimento da barba do Papai Noel ou as expressões de Baltazar. Escolha o exemplo mais próximo do seu desafio.
2. **Desenhe uma silhueta reconhecível.** Use círculos, cilindros e outras formas simples como esboço. Redesenhe os contornos pixel por pixel onde for preciso para dar identidade ao rosto, às mãos, à roupa e à postura. Evite que o personagem acabado pareça um boneco de peças geométricas.
3. **Construa volume com luz e cor.** Defina a direção da luz e agrupe os pixels em áreas claras e escuras que acompanhem a anatomia e as dobras do tecido. Preserve a leitura dos detalhes na resolução original.
4. **Desenhe as mudanças de pose.** Planeje os quadros principais e redesenhe as partes que mudam de forma ou perspectiva. Em um soco, por exemplo, mostre a preparação, o giro do tronco, a extensão do braço e o retorno à guarda. Deslocar apenas o punho com uma barra deixa o corpo rígido.

### Revisão antes da entrega

- [ ] Em tamanho real, dá para reconhecer o personagem e entender a ação pela silhueta?
- [ ] Com zoom, os contornos estão limpos e as articulações se conectam em todos os quadros?
- [ ] Quadro a quadro, as proporções, a direção da luz e os pontos de apoio permanecem coerentes?
- [ ] Na velocidade final, o movimento transmite peso e intenção? Se houver repetição, a passagem do último quadro para o primeiro é natural?

Compare o resultado com a referência escolhida, corrija os problemas visíveis e reveja a animação antes de entregar.

## Criar com outra IA

Abra uma animação de referência e toque em **Guia para IA**. Descreva o que deseja, escolha **Copiar tudo** e cole na IA de sua preferência. O texto inclui o pedido, as regras do PXL+ e o código do projeto aberto. Você também pode baixar o texto e anexá-lo à conversa.

No Pixelaria, use **Colar projeto** para abrir a resposta. O editor não envia seu desenho automaticamente a serviços de IA.

## Formato PXL+

A primeira linha define o tamanho e o nome. A paleta associa símbolos a cores. `Tempo` define a duração de cada quadro em milissegundos. Cada `Barra` controla uma mudança de pose entre quadros. Depois de `Arte`, os comandos desenham as camadas de trás para frente.

O editor aceita até 256 × 256 pixels, 64 quadros e 32 barras por projeto. Consulte o **Guia PXL+** dentro do editor para ver os comandos.
