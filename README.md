# ♟️ XADREZ.exe — Xadrez Tech

Um jogo de xadrez completo desenvolvido em HTML, CSS e JavaScript, com uma interface tecnológica em estilo neon e funcionamento direto no navegador.

O jogo permite enfrentar a CPU em três níveis de dificuldade ou jogar contra outra pessoa no mesmo dispositivo. Conta com regras tradicionais do xadrez, inteligência artificial, histórico de lances, dicas, efeitos sonoros e música procedural.

## 🎮 Como jogar

1. Abra o arquivo `index(2).html` em um navegador moderno.
2. Escolha o modo de jogo:
   - **Contra a CPU:** enfrente o computador.
   - **2 jogadores:** jogue com outra pessoa no mesmo dispositivo.
3. Se estiver jogando contra a CPU, escolha a dificuldade:
   - Fácil
   - Médio
   - Difícil
4. Escolha jogar com as peças brancas, pretas ou com uma cor aleatória.
5. Clique em uma peça para visualizar os movimentos possíveis.
6. Clique em uma casa destacada para realizar o movimento.

## ♜ Regras implementadas

O jogo possui suporte às principais regras do xadrez:

- Movimentação tradicional de todas as peças.
- Xeque e xeque-mate.
- Roque pequeno e grande.
- Captura en passant.
- Promoção de peões para dama, torre, bispo ou cavalo.
- Empate por afogamento.
- Empate por material insuficiente.
- Empate pela regra dos 50 lances.
- Empate por repetição de posição.

## 🤖 Inteligência artificial

A CPU utiliza um mecanismo próprio de busca e avaliação de movimentos.

Características:
- Três níveis de dificuldade.
- Avaliação do valor das peças.
- Consideração de controle do centro do tabuleiro.
- Avaliação do avanço dos peões.
- Busca de movimentos com poda alpha-beta.
- Análise adicional de capturas e promoções.

## 🧰 Funcionalidades

- **Desfazer lance:** permite voltar movimentos anteriores. Contra a CPU, pode desfazer também a resposta do computador.
- **Dica:** destaca um movimento sugerido pelo sistema.
- **Girar tabuleiro:** altera a orientação do tabuleiro.
- **Histórico de lances:** exibe os movimentos realizados durante a partida.
- **Indicador de turno:** mostra de quem é a vez de jogar.
- **Indicação de xeque:** destaca o rei ameaçado.
- **Capturas:** apresenta as peças capturadas e a vantagem material.
- **Promoção:** permite escolher a peça desejada ao promover um peão.
- **Tela de resultado:** informa xeque-mate ou empate e permite iniciar outra partida.

## 🔊 Áudio

O jogo possui áudio gerado diretamente pelo navegador através da Web Audio API.

- Efeitos sonoros para movimentos.
- Sons diferentes para capturas e roques.
- Efeito especial para xeque.
- Sons de encerramento e empate.
- Música procedural em estilo eletrônico.
- Controles independentes para ativar ou desativar sons e música.

## 🎨 Interface

A interface utiliza um visual tecnológico com:
- Tema escuro.
- Cores neon em ciano, verde e magenta.
- Tabuleiro de 8 × 8 casas.
- Destaque para movimentos possíveis.
- Animações de movimentação.
- Layout adaptável para diferentes tamanhos de tela.
- Respeito à preferência do sistema por movimento reduzido.

## 🛠️ Tecnologias utilizadas

- **HTML5:** estrutura do jogo.
- **CSS3:** layout, cores, animações e responsividade.
- **JavaScript:** regras, lógica da partida e inteligência artificial.
- **Web Audio API:** efeitos sonoros e música.
- **DOM API:** atualização dinâmica do tabuleiro e dos controles.

## 🚀 Como executar

Não é necessário instalar dependências ou configurar um servidor.

1. Baixe ou copie o arquivo `index(2).html`.
2. Abra o arquivo diretamente em um navegador moderno.
3. Configure o modo de jogo e comece a jogar.

## 📁 Estrutura do projeto

```text
XADREZ/
│
└── index(2).html
```

Toda a aplicação está concentrada em um único arquivo HTML, incluindo estrutura, estilos, lógica do jogo, inteligência artificial e áudio.

## 📌 Observações

- O jogo funciona diretamente no navegador.
- Não exige instalação de bibliotecas externas.
- A música e os efeitos sonoros dependem do suporte do navegador à Web Audio API.
- A interface e a lógica são executadas localmente.

---

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📄 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

Desenvolvido como um jogo de xadrez para navegador, combinando regras tradicionais, inteligência artificial e uma experiência visual inspirada em tecnologia neon.
